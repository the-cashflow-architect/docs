# AssemblyWright documentation

Source for the AssemblyWright docs site, published with [Mintlify](https://mintlify.com).

This repository contains **documentation only**. The AssemblyWright product code lives in a
separate repository and is unaffected by anything here.

## Structure

| Path | Contents |
| --- | --- |
| `docs.json` | Site config — theme, colors, navigation, navbar, footer |
| `index.mdx` | Landing page |
| `quickstart.mdx` | First-Build walkthrough |
| `concepts/` | Wrights, workflows, review gates, deliverables, Knowledge Base |
| `guides/` | Running a Build, Delivery, integrations, Salesforce |
| `admin/` | Settings, notifications, backup & restore |
| `reference/` | Glossary |
| `logo/`, `favicon.svg` | Brand assets |

Every page listed in `docs.json` navigation must exist as an `.mdx` file at the matching path,
and every `.mdx` file should be reachable from the navigation.

## Local preview

```bash
npm i -g mint
mint dev
```

Then open `http://localhost:3000`.

## Publishing

Mintlify is connected to this repository via its GitHub app. **Pushing to `main` deploys the
site automatically.**

## Writing conventions

AssemblyWright uses a deliberately precise vocabulary — Build (not run), deliverable (not
output), review gate (not checkpoint), owner (not assignee). The full list, including the terms
we avoid, is in [`reference/glossary.mdx`](reference/glossary.mdx). Follow it.
