# Zypher — Marketing Website

A fully static marketing site for **Zypher**, an open-source web framework written in Zig.

- Built with **Astro**
- **No client-side JavaScript** (static-first)
- Dark-mode by default
- Ready for **Cloudflare Pages** with zero configuration

## Local development

```bash
npm install
npm run dev
```

Astro will print the local dev URL.

## Build

```bash
npm run build
```

The static site is generated into:

- `dist/`

## Deploy to Cloudflare Pages

- **Build command**: `npm run build`
- **Output directory**: `dist`
- **Node version**: any modern LTS (Cloudflare defaults are fine)

There are no server-side dependencies and no runtime adapter required.

## Links

Update repository links in `src/config/site.ts`.
