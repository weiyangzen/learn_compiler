# Research: sources/binutils-gdb/opcodes/dep-in.sed

Source group: `group-000542-072a6d41a106`
Grouped report: `Docs/researches/groups/group-000542-072a6d41a106_research.md`

## `sources/binutils-gdb/opcodes/dep-in.sed`
- Purpose: Sed postprocessor for dependency-file text generation.
- Important symbols/configuration: Joins backslash-continued lines (`:loop`, `/\\$/N`), normalizes substituted include paths (`@BFD_H@`, `@INCDIR@`, `@TOPDIR@/include`, `@BFDDIR@`, `@SRCDIR@`), strips specific intl header deps, trims whitespace, then rewrites output into make-style continued lines prefixed by `A`.
- Dependencies: Assumes upstream dependency output contains those placeholders and path patterns. Intended for build-system use rather than runtime code.
- Integration role: Part of opcodes build plumbing, likely transforming generated dependency fragments into make-consumable format.
- Risks: Pattern substitutions are brittle by exact string shape; unexpected path formats or whitespace could alter dependency output incorrectly.
- Study notes: The last substitutions intentionally explode a single normalized line into multi-line backslash-terminated make syntax via `s/ / \\\nB/g`.
