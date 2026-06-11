# Research: sources/bpftrace/scripts/generate_stdlib_docs.py

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/scripts/generate_stdlib_docs.py`
Purpose: regenerate the Helpers section of `docs/stdlib.md` from comment annotations in `src/stdlib/**/*.bt`. Important symbols: `Helper`, parsers for `:function`, `:variant`, `:deprecated_variant`, macro-name extraction, and `write_markdown_doc()` which preserves the rest of the markdown outside `## Helpers`…`## Map Value Functions`. Dependencies/integration: ties stdlib source comments to docs; relies on helper metadata living in `//` comments and macro definitions beginning with `macro`. Risks/study notes: section-boundary replacement is brittle; `variant_has_no_args()` duplicates no-arg spellings without `()`; parser silently treats free-form `//` text as description once a helper is in progress.
