<p align="center">
  <img src="https://raw.githubusercontent.com/vetra-browser/.github/main/assets/logo.svg" width="96" height="96" alt="Vetra Logo" />
</p>

<h1 align="center">Vetra</h1>

<p align="center">
  <strong>Fast, lightweight native desktop browser written from scratch in Rust.</strong><br />
  100% GPU-rendered UI &middot; Live CSS panel customization &middot; Embedded QuickJS scripting &middot; Decoupled web engine
</p>

---

### Engineering Principles

- **Zero web-UI bloat** — browser chrome is rendered natively on the GPU via **GPUI** (no Electron, React, or DOM chrome) with aggressive automatic freeze and renderer teardown for inactive tabs.
- **Live CSS & JS customization** — pixel-level panel layout via hot-reloaded `theme.css` and lightweight event/hotkey scripting via **QuickJS** (`init.js`) without V8 overhead.
- **Decoupled engine boundary** — clean `WebEngine` trait isolating browser core & UI from web rendering backends, powered by Blink (**CEF**) today and architected for future engines.
- **Verifiable supply chain** — first-party prebuilt CEF distributions in [`vetra-browser/cef-builds`](https://github.com/vetra-browser/cef-builds) are compiled directly from upstream `chromiumembedded/cef` and Google Chromium on isolated GitHub-hosted runners with cryptographic **SLSA build provenance attestations** and git-pinned SHA-256 checksums.
