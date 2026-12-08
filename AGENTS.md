# Repository Guidelines

## Config

- Every time you add a new page, run `mint broken-links` to check out broken links and fix

## Model Lifecycle Sync (Required)

- A model removal, disablement, or public-catalog hide in `/Users/tony/backend/gin-ai-api` must include a documentation audit in this repository. A retained backend adapter or submit route may exist for compatibility and does not by itself make the model public.
- Update every current public surface that applies: English and Chinese model pages, endpoint pages, `docs.json` navigation, home/catalog cards, pricing, agent guides, OpenAPI manifests/generators, and the generated `api-reference/openapi.json` artifact.
- The same applies to model launches. Add the model's rows to the tables in `api-reference/overview.mdx` and `zh/api-reference/overview.mdx` (`scripts/check-openapi-contract.mjs` fails if a public model is missing or a retired one is still listed).
- Search for every retired model key and display name after editing. Remove stale current-state claims, but preserve dated changelog and audit history; annotate historical references only when their context is ambiguous.
- Run the OpenAPI and agent-document checks plus `mint broken-links`. Confirm retired keys are absent from current public surfaces before handing off the change.

## Project Structure & Module Organization

- Root config lives in `docs.json`; keep navigation, theme colors (`primary` orange palette), and branding (`logo/`, `favicon.svg`) in sync with page additions.
- Navigation has four tabs per language: Guides, API reference, Pricing, Changelog (中文：指南、API 参考、定价、更新日志). Model guide and endpoint pages sit in a nested group named after the model maker (the `provider` from `GET /pricing`) inside their modality group; put a new model in its maker's group in both languages, or add a new maker group.
- The API reference tab opens with the API guide group (`api-reference/overview`, `api-reference/rate-limits`, `api-reference/error-codes`). Rate limits come from `rate_limit` in gin-ai-api `configs/config.yaml`; error bodies come from gin-ai-api `pkg/response/errors.go`. Update these pages and the error examples in `scripts/update-openapi-schema.mjs` when either changes.
- Top-level guides include `index.mdx`, `quickstart.mdx`, and `development.mdx`; topical content sits under `essentials/` and `ai-tools/`.
- API docs live in `api-reference/`, with endpoint examples in `api-reference/endpoint/`; update page slugs to match filenames.
- Reusable snippets belong in `snippets/`; shared assets go in `images/` and `logo/`. Avoid orphan files—every new page should be linked from `docs.json` navigation.

## Build, Test, and Development Commands

- Install the Mintlify CLI (one time): `npm i -g mint`.
- Preview locally from the repo root: `mint dev` (serves at `http://localhost:3000`, hot reloads on save).
- Refresh the CLI if preview misbehaves: `mint update`.
- Rely on the preview to catch MDX or navigation issues before pushing.

## Coding Style & Naming Conventions

- Write pages in MDX with YAML frontmatter containing `title` and `description` (use double quotes). Start content with a level-2 `##` heading.
- Use kebab-case filenames (e.g., `api-reference/endpoint/create.mdx`) and PascalCase for Mintlify components (`<Card>`, `<Columns>`, `<Accordion>`).
- Keep paragraphs short, prefer lists for steps, and use Mintlify components for structure over raw HTML. Links and anchors should be relative to the docs root.

## Testing Guidelines

- Run `mint dev` and manually click through navigation groups defined in `docs.json` to confirm anchors and tabs render.
- Check the console for MDX warnings and ensure code blocks use the intended language tag.
- Validate new assets resolve from `images/` or `logo/` and that imported snippets exist under `snippets/`.

## Commit & Pull Request Guidelines

- Follow Conventional Commit prefixes seen in history (`feat`, `chore`, etc.) with concise, present-tense summaries.
- PRs should note which pages changed, navigation updates in `docs.json`, and any new assets/snippets. Include a local preview URL or screenshots when UI changes are visible.
- Keep changes atomic: one feature or doc topic per PR; describe any deviations (e.g., drive-by fixes) explicitly.

## Security & Configuration Tips

- Do not commit secrets or tokens; links in `docs.json` should use public destinations only.
- Align new brand colors with the existing orange palette unless intentionally re-theming, and verify contrast in the preview.
- Review external embeds or iframes for mixed content and sandboxing needs before inclusion.

## Upstream vendor confidentiality

- Never name upstream providers or channels (KIE / kie.ai, APIMart, yyrouter, ephone, DashScope, Ark/BytePlus endpoints, etc.) in public docs, model pages, pricing copy, changelogs, or UI text. Do not link to their docs or pricing pages, cite their costs, or describe primary/backup routing. Describe only the model (maker, e.g. Google / OpenAI / ByteDance), the Wizzx request contract, and Wizzx credits. Source links should point to the model maker (Google DeepMind, OpenAI, ByteDance Seed, etc.). Admin-only pages are exempt.
