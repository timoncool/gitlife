<p align="center">
  <img src="app/icon.svg" width="80" height="80" alt="GitLife logo" />
</p>

<h1 align="center">GitLife</h1>

<p align="center">
  <strong>Your life as a GitHub contribution graph.</strong>
</p>

<p align="center">
  <a href="https://gitlifeio.vercel.app">Live Demo</a> &middot;
  <a href="#features">Features</a> &middot;
  <a href="#getting-started">Getting Started</a> &middot;
  <a href="#contributing">Contributing</a>
</p>

<p align="center">
  <a href="https://gitlifeio.vercel.app"><img src="https://img.shields.io/badge/demo-live-brightgreen?style=flat-square" alt="Live Demo" /></a>
  <img src="https://img.shields.io/github/license/timoncool/gitlife?style=flat-square" alt="License" />
  <img src="https://img.shields.io/github/stars/timoncool/gitlife?style=flat-square" alt="Stars" />
  <img src="https://img.shields.io/badge/languages-7-blue?style=flat-square" alt="Languages" />
  <img src="https://img.shields.io/badge/Next.js-16-black?style=flat-square&logo=next.js" alt="Next.js" />
</p>

---

## What is this?

The ["life in weeks"](https://waitbutwhy.com/2014/05/life-weeks.html) idea has been around for a while — your entire life fits into a grid of ~4,000 cells. GitLife overlays real GitHub commit history on top.

Enter any GitHub username in the search bar — no sign-up needed. Sign in with GitHub to include your private commits. The life expectancy calculator uses real country baselines from World Bank (217 countries) and 21 personal health factors from peer-reviewed studies.

> **Try it now:** [gitlifeio.vercel.app](https://gitlifeio.vercel.app)

## Features

- **Life Grid** — ~4,000 cells from birth to expected death. Weeks/months/years scale selector.
- **GitHub Commits** — Your real commit history mapped onto your life timeline.
- **Life Expectancy Calculator** — World Bank baseline (217 countries) + 21 health factors with DOI-linked sources.
- **30 Famous Developers** — Torvalds, Karpathy, Evan You, Dan Abramov and 26 others with real GitHub data.
- **Leaderboard** — Community rankings + famous devs. Sort by commits, streaks, active weeks.
- **7 Languages** — en, zh, es, pt, ru, de, ja.
- **Dark/Light/System** theme.
- **No tracking, no ads.** Sign in to save your profile and join the leaderboard.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | [Next.js 16](https://nextjs.org) (App Router) |
| Auth | [Better Auth](https://www.better-auth.com/) (GitHub OAuth) |
| Database | [Neon Postgres](https://neon.tech) + [Drizzle ORM](https://orm.drizzle.team) |
| UI | [shadcn/ui v4](https://ui.shadcn.com) + [Tailwind CSS v4](https://tailwindcss.com) |
| i18n | [next-intl](https://next-intl.dev) |
| Deploy | [Vercel](https://vercel.com) |

## Getting Started

```bash
git clone https://github.com/timoncool/gitlife.git
cd gitlife
npm install
```

Create `.env.local`:

```env
DATABASE_URL=postgres://...
BETTER_AUTH_SECRET=your-secret-here
BETTER_AUTH_URL=http://localhost:3000
NEXT_PUBLIC_BETTER_AUTH_URL=http://localhost:3000
GITHUB_CLIENT_ID=your-client-id
GITHUB_CLIENT_SECRET=your-client-secret
GITHUB_PAT=ghp_...  # optional, for higher API limits
```

```bash
npx drizzle-kit push
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Famous Developers Included

Linus Torvalds (Linux) · Evan You (Vue.js) · Dan Abramov (React) · Andrej Karpathy (Tesla AI) · Ryan Dahl (Node.js/Deno) · Guido van Rossum (Python) · Brendan Eich (JavaScript) · Solomon Hykes (Docker) · Mitchell Hashimoto (Terraform) · Salvatore Sanfilippo (Redis) · Rich Harris (Svelte) · Sindre Sorhus (1000+ npm) · Guillermo Rauch (Vercel) · and 17 more...

## Contributing

The famous devs list, translations, and health factors are all plain JSON. Fork, edit, PR. The codebase is standard Next.js + TypeScript.

## Other Projects by [@timoncool](https://github.com/timoncool)

| Project | Description |
|---------|-------------|
| [ACE-Step Studio](https://github.com/timoncool/ACE-Step-Studio) | AI music studio — songs, vocals, covers, videos |
| [VideoSOS](https://github.com/timoncool/videosos) | AI video production in the browser |
| [Bulka](https://github.com/timoncool/Bulka) | Live-coding music platform |
| [ScreenSavy.com](https://github.com/timoncool/ScreenSavy.com) | Ambient screen generator |
| [telegram-api-mcp](https://github.com/timoncool/telegram-api-mcp) | Full Telegram Bot API as MCP server |
| [civitai-mcp-ultimate](https://github.com/timoncool/civitai-mcp-ultimate) | Civitai API as MCP server |
| [trail-spec](https://github.com/timoncool/trail-spec) | TRAIL — cross-MCP content tracking protocol |

## Support the Author

I build open-source software and do AI research. Most of what I create is free and available to everyone. Your donations help me keep creating without worrying about where the next meal comes from =)

<!-- donate:start -->
<p>
<a href="https://app.lava.top/products/b2b5622d-76aa-4f3f-a551-863974877dc5/46fa7e6f-7a34-4c7c-b171-fab47d03eae0?currency=USD"><img src=".github/donate/en-lava-button-7bb523e7.svg" alt="From any country, including China. One-time donation · Monthly support. Visa · Mastercard · Apple Pay · PayPal · JCB · Diners Club · Discover · PIX · SEPA · iDEAL / Wero · Bancontact · MB WAY · Mir · SBP" width="450"></a>&nbsp;&nbsp;<a href="https://boosty.to/neuro_art"><img src=".github/donate/en-boosty-button-024a53dd.svg" alt="From Russia, Belarus or CIS. Monthly subscription. Visa / Mastercard from any country (USD, EUR) · Russian cards (Mir) · SBP · SberPay" width="370"></a>
</p>
<p>
<a href="DONATE.md"><b>All the ways to support, with instructions</b></a> · <a href="https://timoncool.github.io/YuE2-Studio/donate.html">on the site</a>
</p>
<!-- donate:end -->

## Star History

<a href="https://github.com/timoncool/gitlife/stargazers">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="docs/stars-dark.svg" />
   <source media="(prefers-color-scheme: light)" srcset="docs/stars-light.svg" />
   <img alt="Star History Chart" src="docs/stars-light.svg" />
 </picture>
</a>

## License

MIT
