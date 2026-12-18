# Wang Weixuan · wangbons

**Independent developer in China building small, paid digital products for freelancers.**

I ship the whole thing end to end — the product idea, the templates themselves, the storefront, checkout, and customer support.

## What I've shipped

### [Freelancer Invoice & Contract Kit](https://shop.wangbon.xyz/) — live
A **$19 one-time** digital download for freelancers and solo consultants: six editable Google Docs & Sheets templates plus a getting-started guide.

- Auto-calculating invoice & receipt spreadsheet
- Plain-English independent contractor agreement
- Proposal & scope of work
- Client onboarding checklist
- Five payment-reminder email scripts
- Simple pricing calculator

Sold through [Creem](https://www.creem.io/) as merchant of record; the storefront is at [creem.io/stores/wangbons](https://www.creem.io/stores/wangbons). The shop covers the boring-but-important parts too: [Terms of Service](https://shop.wangbon.xyz/terms.html), [Privacy Policy](https://shop.wangbon.xyz/privacy.html) and a [Support / FAQ page](https://shop.wangbon.xyz/support.html).

## How the shop is built

| Piece | Stack |
|---|---|
| Storefront | Static HTML on GitHub Pages — [`wangbons-shop`](https://github.com/wangbon1/wangbons-shop), custom domain `shop.wangbon.xyz` |
| Payments | [Creem](https://creem.io) — merchant of record, hosted checkout, $19 USD one-time |
| Second checkout path | Cloudflare Worker + `@waffo/pancake-ts` — [`wangbons-pay`](https://github.com/wangbon1/wangbons-pay): server-side checkout creation, signed Waffo webhooks verified on the raw body and stored in Workers KV. Public source; credentials live in Worker secrets. *Production approval pending.* |
| Product delivery | 6 editable `.docx` / `.xlsx` templates + guide, packaged as a ZIP, delivered by emailed download link |

## Other things I've built

- **[frontend-demos](https://github.com/wangbon1/frontend-demos)** — three zero-dependency, single-file HTML experiments: a Canvas sand-stabilisation mini-game (inspired by my soil & water conservation studies), a drag-and-drop sprite-sheet frame slicer that runs entirely in the browser, and a hit-feel parameter lab. Download any `.html` and double-click to run.

## Tools I work with

JavaScript / Node.js · Python · HTML & CSS · Google Docs & Sheets · Cloudflare Workers · GitHub Pages · GitHub

## Contact

Shop & support: [shop.wangbon.xyz](https://shop.wangbon.xyz/) · wangbon3@outlook.com
