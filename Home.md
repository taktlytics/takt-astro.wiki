# @vskstudio/takt-astro

Astro integration for [Takt](https://github.com/taktlytics/takt-core), privacy-friendly analytics. It injects a tiny browser runtime that boots Takt, fires the initial pageview, and tracks client-side navigations — including [Astro View Transitions](https://docs.astro.build/en/guides/view-transitions/).

## Install

```sh
pnpm add @vskstudio/takt-astro @vskstudio/takt-core
```

Both are peer dependencies: `astro` (`>=4`) and `@vskstudio/takt-core` (`>=0.10.0` since 0.8.0 of this package, `>=0.9.0` before). Since 0.10.0 of this package, `@vskstudio/takt-core` must be `>=0.12.1`.

## Usage

Pick **one** of the two paths below — not both. Both boot core's default instance, so combining them would just re-initialise.

### Integration (recommended)

```js
// astro.config.mjs
import { defineConfig } from 'astro/config'
import takt from '@vskstudio/takt-astro'

export default defineConfig({
  integrations: [takt({ domain: 'example.com' })],
})
```

### `<Takt />` component

For per-layout control, place the component in a layout `<head>`:

```astro
---
import Takt from '@vskstudio/takt-astro/Takt.astro'
---
<head>
  <Takt domain="example.com" />
</head>
```

## Options

Both the integration and the component accept the same options:

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `domain` | `string` | `location.hostname` | Site identifier sent with every event. |
| `endpoint` | `string` | `/api/event` | Ingestion endpoint. |
| `outbound` | `boolean` | `false` | Auto-track outbound link clicks. |
| `files` | `boolean` | `false` | Auto-track file downloads. |
| `spa` | `boolean` | `true` | Track client-side navigations. |
| `respectDnt` | `boolean` | `true` | Suppress events when Do Not Track is on. |
| `excludeLocalhost` | `boolean` | `true` | Suppress events on localhost / private IPs. |
| `exclude` | `string[]` | – | Path prefixes never tracked, e.g. `['/app', '/account']` (segment-bounded, checked at send time). |
| `debug` | `boolean` | `false` | Log each payload to the browser console (`console.debug`) before sending it. |
| `scrubUrl` | `(url: string) => string` | – | **Integration only** (a function cannot cross the component's JSON config). Rewrite each URL before it is sent: page, referrer, and the `url` prop of outbound-link and file-download events. Must be self-contained, since it is stringified at build time. |
| `redactRoutes` | `string[]` | none | Route patterns sent in place of the real path, e.g. `['/verify/[token]']` sends `/verify/[token]` instead of `/verify/abc123`. See [Route redaction](#route-redaction). |
| `routeTemplates` | `boolean` | `false` | Send every page as its Astro route template (`/blog/[slug]`), read from `Astro.routePattern`. Needs Astro 5 and the route meta, see [Route redaction](#route-redaction). |
| `redactUndecodablePaths` | `boolean` | `true` | Send an undecodable path as `/[redacted]`. `false` decodes it leniently. Since 0.10.0. |
| `track404` | `boolean` | `false` | Report 404 pages. |
| `fileExtensions` | `string[]` | none | Narrow `files` to these extensions. Since 0.10.0. |

## View Transitions

Astro's client router navigates via `history.pushState`. Core's SPA tracking patches `pushState`, so a single pageview fires per client navigation — including View Transitions DOM swaps — while `init()` fires the one initial pageview. That single source means navigations are never double-counted. The runtime is SSR/prerender safe — it only runs in the browser.

## Route redaction

Since 0.8.0 (with `@vskstudio/takt-core` 0.10.0). Query strings are stripped by default, but path segments are sent as they are, so `/verify/abc123` leaks the token. List the sensitive routes in `redactRoutes` and every matching path is sent as its pattern, while the other pages keep their real path:

```js
takt({ redactRoutes: ['/verify/[token]', '/invoices/[id].pdf'] })
```

The rule covers the page URL, same-origin referrers, outbound and download link destinations, and 404 paths. Patterns use Astro's syntax (`[param]`, `[...rest]`) and also accept `:param` and `*`.

To send every page as its route template instead (`/blog/hello` becomes `/blog/[slug]`), turn on `routeTemplates`. Astro knows the template on the server (`Astro.routePattern`), so it travels in a `<meta name="takt:route">` tag that the runtime reads at each pageview, including after a ClientRouter navigation. With the integration, render that tag with `<TaktRoute />` in the `<head>` of your layout:

```js
// astro.config.mjs
export default defineConfig({
  integrations: [takt({ routeTemplates: true })],
})
```

```astro
---
import TaktRoute from '@vskstudio/takt-astro/TaktRoute.astro'
---
<head>
  <TaktRoute />
</head>
```

The `<Takt />` component renders the tag itself when `routeTemplates` is set:

```astro
<Takt domain="example.com" routeTemplates />
```

`Astro.routePattern` exists from Astro 5. On Astro 4 no tag is rendered, so `redactRoutes` still applies and the real path is sent otherwise. This mode merges every article of a public blog into one row, so it suits private areas better; `redactRoutes` is usually the right tool for a public site. The CDN snippet of `@vskstudio/takt-core` does not support these options. Details and pattern syntax: [core wiki, Privacy](https://github.com/taktlytics/takt-core/wiki/Privacy#route-redaction).

Since 0.10.0 (with `@vskstudio/takt-core` 0.12.1), a path that cannot be decoded, such as one with a malformed percent escape, is sent as `/[redacted]` by default, since the raw value may hide a secret. Pass `redactUndecodablePaths: false` to the integration (or the `<Takt />` prop) to decode it leniently instead.

## Custom events

Re-exported from core for convenience:

```js
import { track } from '@vskstudio/takt-astro'

track('Signup', { revenue: { amount: '9.00', currency: 'USD' } })
```

## Consent

`optOut`, `optIn` and `isOptedOut` are re-exported from core. They do not wait for the runtime to boot: they read and write the stored choice (`takt_ignore` in localStorage) directly. A consent banner can therefore run before the injected runtime, and the instance it boots later honours the choice. Call them from a client-side `<script>`, since the choice lives in the browser.

```astro
<button id="analytics-toggle"></button>
<script>
  import { isOptedOut, optIn, optOut } from '@vskstudio/takt-astro'
  const button = document.getElementById('analytics-toggle')
  const render = () => {
    if (button) button.textContent = isOptedOut() ? 'Enable analytics' : 'Disable analytics'
  }
  button?.addEventListener('click', () => {
    isOptedOut() ? optIn() : optOut()
    render()
  })
  render()
</script>
```

## Widgets

Thin wrappers around Takt's server-rendered badge SVG and embed iframe.

```astro
---
import Badge from '@vskstudio/takt-astro/Badge.astro'
import Embed from '@vskstudio/takt-astro/Embed.astro'
---
<Badge domain="example.com" variant="d" />
<Embed domain="example.com" theme="dark" />
```

`Badge` renders an `<img>` with props `domain`, `variant` (`'a' | 'b' | 'd'`), `glyph` (`'unplug' | 'dash' | 'off' | 'eyeoff'`), `lang` (`'fr' | 'en'`), and `host`. Its `alt` defaults to `"takt"` and can be overridden.

`Embed` renders an `<iframe>` with props `domain`, `theme` (`'light' | 'dark' | 'auto'`), `lang`, `host`, `width` (default `404`), `height` (default `264`), and `title` (default `"takt"`). The iframe is sandboxed (`sandbox="allow-scripts allow-same-origin"`) and ships a fixed `referrerpolicy="strict-origin-when-cross-origin"`; both are locked and cannot be weakened by a consumer.

Extra attributes pass through to the underlying element, but the built `src` is locked and cannot be overridden. The optional `host` must be an absolute `http(s)` URL — core validates it and throws on anything else (e.g. a `javascript:` URL), and reduces it to its origin (dropping path/query). An empty `host` resolves same-origin.

Component subpaths: `@vskstudio/takt-astro/Takt.astro`, `/TaktRoute.astro`, `/Badge.astro`, `/Embed.astro`.

## License

MIT

---

### Links
- **Repository**: [github.com/taktlytics/takt-astro](https://github.com/taktlytics/takt-astro)
- **npm**: [`@vskstudio/takt-astro`](https://www.npmjs.com/package/@vskstudio/takt-astro)
- **Core**: [takt-core](https://github.com/taktlytics/takt-core) · [its wiki](https://github.com/taktlytics/takt-core/wiki)
