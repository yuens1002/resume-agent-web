# Changelog

## [Unreleased]

- 2026-12-29 — chore(covers): add the clopper-mill cover target and let the capture script take slugs, so one cover can be re-shot without touching the others

- 2026-09-27 — fix(resume): printable résumé follows the backend's résumé conventions and fits one page (issue #36)
  - Skills print as one labelled, comma-separated row per category; an older flat list prints as a single row
  - LinkedIn left out of the printed header
  - Print-only layout at US Letter with 0.5in margins; a fit step scales type and spacing down, to a floor, until the résumé fits one page
  - Employment dates print as month and year ("Jan 2023 – Aug 2023", "Present"); on-screen cards keep the compact year style
  - Rubric badge shows the score out of 5, the backend rubric's real maximum

- 2026-09-06 — feat(query): render the `publications` envelope field as linked source pills — resume-agent's `/query` now returns a `publications[]` envelope (the parallel of `project_slugs`) for each publication an answer cites, resolved server-side from the profile record; this is the only channel that reaches a browser visitor, since this app requests conversational style (no prose `Sources:` block) and `sanitizeAnswer` strips one anyway. `SourcePills` now resolves a `sources[]` entry of the form `publications.<slug>` against that envelope and renders the piece's title, linked to its `canonical_url`, instead of the raw path — falling back to the raw string whenever it can't resolve confidently (unknown slug, older backend with no envelope, non-publication source). Slug matching mirrors the backend's own longest-slug-prefix resolution rather than splitting at the first dot, since `upsert_publication` allows a dotted slug and a naive split could link the wrong publication; `canonical_url` is also required to be `http(s)` before it's ever rendered as an `href` (issue #34)

- 2026-08-12 — fix(match): handle new `/match` scoring response shape — the backend's `POST /match` replaced the fixed `scoring:{skills,experience,domain}` object (each carrying a 50/30/20-weighted `.score`) with a variable-length `required_qualities[]`/`scored_qualities[]` list, each quality tagged by category (skill/experience/domain), importance, verdict, and evidence grade; the fit-check UI still destructured the old shape and would throw the next time a real JD was submitted. `types.ts`'s `MatchScoring` now mirrors the live shape, and the score-bars section groups `scored_qualities` by whichever categories a given JD actually raises, captioning each bar `matched/total` instead of a fixed weight — no more hardcoded 50%/30%/20% (issue #32)

- 2026-08-05 — feat(seo): per-observation pages, archive index, and a publish preflight — `/observations/:id` now renders each authored note as its own crawlable document (schema.org `BlogPosting`, unique title/description/canonical), and `/observations` becomes a month-grouped archive index of compact rows linking to them, replacing the collapsed-`<details>` full-text dump that ran ~13,000px on a phone. Notes at or under `DETAIL_PAGE_MIN_CHARS` (280) render inline on the index and get no URL of their own — a 55-character note published as a standalone page would be thin content and would duplicate the index besides; that threshold is a *presentation* call, never an authored/machine one, which belongs to the backend flag. The client-side heuristic is deleted outright, **including its 120-char length floor** — with a real signal from resume-agent#222 a floor only silently drops short authored notes. The fetch now asks for `?authored=1&limit=500` explicitly (the listing default is deliberately additive) and treats the envelope `authored` echo as a capability probe, since an unknown query param on that endpoint returns 200 with plausible JSON and is otherwise indistinguishable from success; a missing echo or a `truncated` response warns rather than silently publishing the wrong set. New `scripts/preflight-public-surface.mjs` gates a deploy: corpus integrity, a secret/PII sweep, configurable private-repo mentions, sitemap validity, 200 + unique canonical/title across every sitemap URL, and a diff of what this deploy newly exposes versus the live sitemap. It prints and never writes — it reads the whole public corpus, which is exactly the data you do not want sitting in a file someone later commits — and findings report a match's type and location, never its value. Its first run caught 4 pairs of duplicate `<title>`s from notes captured in one session sharing an opening and a date; a longer excerpt does not separate them (collisions survive to 140 chars), so new `observationTitles` resolves titles against the whole corpus and appends the topic that genuinely differs. 4 new unit tests (51 total)

- 2026-07-29 — feat(seo): server-render crawlable pages, sitemap, and OG images — `/projects`, `/projects/:slug` and `/observations` are now real per-route documents (shared built shell, React bundle dropped, content rendered server-side) with a unique title, description and self-canonical each, instead of the SPA shell every path returned before; adds a real `/sitemap.xml` built from the cached profile (advertised in `robots.txt`) plus `og:image`/`twitter:card`, with per-project images derived from `project.cover` (`.webp` → 1200×630 `-og.jpg`, since LinkedIn won't render WebP previews) and a site default generated from the live site. Everything is driven by backend data, so a fork publishes its own pages. Search Console showed the sub-routes were never crawled at all — nothing linked to them and there was no sitemap — so discovery, not rejection, was the actual gap. Two shared-CSS fixes fall out of reusing the SPA's classes on real anchors: `.btn`/`.chip` rendered as `<a>` were underlined (already true in the SPA), and `.dsec` overflowed phone viewports on unbreakable backend tokens such as a 42-character `(NONE/ACTIVE/TRIAL/EXPIRED/CANCELLED/INACTIVE)` — both also fix the existing slide panel. Per-observation pages are deliberately deferred: the feed mixes authored notes with machine-generated sync entries that `?type=` can't separate, so a topic + length heuristic filters the index (14 of 25) until the backend ships a first-class flag (resume-agent#222)

- 2026-07-13 — feat(projects): surface OEP git-evidence signature verification — the project detail panel now calls the backend's `/verify/git-evidence` endpoint and shows a "Verified" badge, linking to the published OEP public key, when a project's git history is cryptographically signed and untampered; substantiates the landing lede's "verifiable, not just claimed" claim (only the passing state renders — unsynced/unsigned/misconfigured/error states stay silent)

- 2026-07-13 — feat(greeting): replace bio lede with provenance messaging — the landing paragraph under the headline no longer shows the candidate's profile summary; it now explains how to interact (ask a question, or click a starter chip) and states the honesty stance (cited work is backed by git history)

- 2026-07-11 — feat(chips): add "Run the full fit check" follow-up chip from `fit_question` flag — after resume-agent's narrate-first routing pivot (resume-agent#195/#199), a question ABOUT fit narrates instead of opening the match tool; the frontend now offers the tool as a deterministic follow-up chip (same client-side, no-round-trip pattern as the resume/work starter chips), driven by the backend's `QueryResponse.fit_question` signal rather than re-guessing intent from text

- 2026-07-10 — fix(types): ScrollNav's `useRef<T>()` called with zero arguments, which React 19's types no longer allow (the zero-arg overload was removed) — pass `undefined` explicitly, matching the actual `T | undefined` intent

- 2026-07-10 — fix(work-chip): render "Show recent work" (and its "show more" follow-up) deterministically from the already-loaded profile instead of routing through /query's action_intent classification — that judgment proved unreliable for this exact question + the "human" caller-context the frontend always sends (resume-agent#180–#190)

- 2026-07-09 — feat(query): consume `action_intent` to replace `FIT_RE` free-text routing — arbitrary phrasing like "show me [name]'s resume" now opens the job-fit tool via the model's own tool-call judgment instead of a fixed regex phrase list; the starter chip anchor stays a deterministic client-side shortcut (resume-agent#174, resume-agent#180)
- 2026-07-01 — fix(intent): derive render kind from `project_slugs` instead of a pre-response keyword guess — a question the frontend pre-classified as "about" (or no card) that the backend actually answers with specific projects now correctly renders the project card; stopgap ahead of real tool-calling on the backend (resume-agent#174)
- 2026-07-01 — feat(cards): render per-project demo button label (backend `urlLabel` → `links.demoLabel`) with fallback to "Live demo"
- 2026-06-29 — feat(ui): wire project_slugs and shown_projects context; fix resume chip trigger
- 2026-06-29 — chore(ui): remove "what sets apart" starter chip and rename "match a job" to first-name resume
- 2026-06-29 — feat(profile): prefer tagline over preferred_roles in header display with fallback chain
- 2026-06-08 — fix(cards): source-driven project display — WorkResult now renders projects named in the /query sources array (in source order) instead of a hardcoded featured+2 selection; strip trailing LLM invitation-to-follow-up sentences from answer prose to eliminate duplicate chips

- 2026-06-07 — fix(intent): remove bare 'work' keyword from work render classifier — was matching "what kind of work is Sunny looking for?" (availability question) as a project card trigger; tighten 'tell me about you' to require trailing space so it doesn't match "tell me about your projects"

- 2026-06-07 — fix(followup): filter follow-up suggestions already asked in the current conversation — prevents repeated chips across turns

- 2026-06-07 — fix(scroll-nav): direction-intent detection — show ↑/↓ only after 80px sustained scroll in one direction; hide at top/bottom; hide on idle; net-distance threshold robust against trackpad jitter

- 2026-06-04 — fix(style): remove body::before decorative gradient overlay — eliminated the blue-tinted radial shade visible in the top portion of the page

- 2026-06-04 — feat(ux): third-person voice for chips and composer
  - starter chips now use the candidate's first name derived from the live profile — no hardcoding; e.g. "Tell me about [name]", "What are [name]'s strengths?", "What's [name]'s availability?"
  - composer hint chips follow the same pattern: "How does [name] approach testing?", "How do I reach [name]?"
  - composer placeholder updated to match: "Ask anything about [name]…"
  - framing shifts from first-person (asking the candidate) to third-person (asking about the candidate), matching how the LLM already responds
  - fix(menu): remove text-decoration underline from Agent card and GitHub links in the ⌘ menu

- 2026-06-04 — feat(ux): progress bar on résumé load + mobile layout fixes
  - animated ease-out progress bar (0→92% over 55s) + percentage counter shown while résumé generates
  - wording: "Tailoring résumé…" (removed "your")
  - mobile: show `.hdr-role` tagline with text-overflow ellipsis instead of hiding it
  - mobile: force `.skillgrid` to single column (`grid-template-columns: 1fr`)

- 2026-06-04 — feat(greeting): reorder and retitle starter chips
  - replace "Experience with AI?" with "What are your strengths?" — maps to the recruiter strengths question, surfaces predominant experience across all past and current work
  - replace "Are you available?" with "What's your availability?" — more natural phrasing
  - reorder chips: Tell me about yourself → Show recent work → What are your strengths? → What's your availability? → Match a job & tailor my résumé
  - add 'strength' keyword to the about render-intent classifier so the strengths chip attaches the skills + employment card

- 2026-06-04 — feat(ui): typewriter answer reveal and sharpened greeting headline
  - replace fade-in with word-by-word typewriter reveal; duration capped at 700ms total so long answers burst in fast, short ones feel natural (~15ms/word)
  - blinking cursor tracks the live edge during reveal; disappears when last word lands, triggering sources + follow-up chips
  - `prefers-reduced-motion` and `?instant=1` both bypass the animation
  - greeting headline rewritten from first-person persona to idea-voice: "Ask the questions every static résumé hides from"

- 2026-06-04 — feat(docx): render website field in contact header — positioned after email, before github/linkedin; closes #144

- 2026-05-30 — feat(forkable): make the site open-source/forkable — identity-free head, LICENSE, fork README
  - derive `<title>`/`og:title` from the live profile name and `canonical`/`og:url` from `VITE_SITE_URL` (build-time `%VITE_SITE_URL%`); no person/domain hardcoded in the served HTML
  - add MIT `LICENSE`; rewrite `README` with the "why this exists" thesis, the OB1/Open Brain lineage + credit, a fork quickstart, and customization guide
  - `.env.example` reframed as fork guidance (point the URLs at your own resume-agent)
- 2026-05-30 — feat(seo): machine-readable surface (JSON-LD, noscript, llms.txt) for LLM consumers
  - server injects `schema.org/Person` JSON-LD + a crawlable `<noscript>` profile + discovery `<link>`s, so a non-JS fetch of the site is no longer an empty shell
  - serve real `/robots.txt` (welcomes AI bots) and `/llms.txt` (candidate summary + query endpoints); redirect `/.well-known/agent-card.json` and `/openapi.json` to the backend
  - derive the published role from live `availability.preferred_roles` and inject the `<meta description>`/`og:description` from the live summary — no hardcoded title/description drift
  - profile is cached in memory (loaded at boot, refreshed every 10 min) so the hot path stays ~0ms and edits propagate without a redeploy
- 2026-05-30 — feat(ux): richer sample JDs, run-once chip cue, and conversational pre-wire
  - rewrite the sample-JD pills as realistic, keyword-dense postings (SFE 80% apply · Full-Stack AI 94% apply · Lead 56% pass) so the demo scores are representative
  - first starter chip: replace the solid "looks-selected" fill with a single run-once attention cue (pop + accent ripple), then it rests; reduced-motion safe
  - pre-wire conversational mode: send `x-agent-type: human` on `/query` (CORS-verified) so human-visitor answers shorten automatically once resume-agent ships the mode — no redeploy
  - dev workflow: local-first (`npm run dev` on `:5000`); add project `CLAUDE.md`; retire the Railway staging service
- 2026-05-30 — feat(answer): render /query answers as on-brand markdown with mobile/UX fixes
  - integrate the design-system `.richtext` prose scope + `.t-*` type scale
  - render answers with `react-markdown` + `remark-gfm` (fade-in reveal); `sanitizeAnswer` strips inline `[n]` citations and the trailing `Sources:` block
  - fix mobile horizontal overflow: long follow-up chips now wrap
  - lock background scroll while an overlay is open (no double scrollbar on the project deep-dive)
  - treat "Match a job & tailor my résumé" (and similar) as a tool trigger that opens the JD/match UI directly instead of querying the LLM
  - agent-card menu row shows host-only (`agent.yuens.me`)
