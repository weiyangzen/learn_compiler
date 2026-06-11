# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/parse/nosubspace.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/nosubspace.s`
- Purpose: Procedure parsing in a manually selected `$TEXT$` space without explicit subspace setup.
- Important symbols/configuration: Starts with `.SPACE $TEXT$`; exports `mpn_add_n`; loop uses `ldws,ma`, `addc`, `addib,<>`, `stws,ma`, and returns carry in `%r28`.
- Dependencies/integration: Mixes space selection with a normal `.PROC/.CALLINFO/.ENTRY` function body.
- Risks/study notes: Useful for understanding section defaults and whether code emission works without `.SUBSPA $CODE$`.
