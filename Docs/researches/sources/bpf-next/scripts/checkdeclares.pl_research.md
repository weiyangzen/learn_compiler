# Research: sources/bpf-next/scripts/checkdeclares.pl

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/scripts/checkdeclares.pl`
- Purpose: scans headers for duplicate forward declarations of the same `struct`.
- Important symbols: simple regex `^\s*struct\s*(\w*);$` and per-file hash counts.
- Dependencies/integration: standalone Perl linter over specified files.
- Risks/study notes: intentionally naive: it ignores macros/ifdef structure and only matches plain forward declarations, so it is best used for manual cleanup rather than strict CI enforcement without context.
