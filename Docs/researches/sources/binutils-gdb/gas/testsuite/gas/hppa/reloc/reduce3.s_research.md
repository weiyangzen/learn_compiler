# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/reduce3.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/reduce3.s`
- Purpose: Simple global-data relocation reduction case.
- Important symbols/configuration: Data objects `blah`, `foo`, `yabba`; function `bar` materializes `yabba-$global$` and stores `2` into it.
- Dependencies/integration: Exercises `L'`/`R'` global-data addressing against a normal exported variable.
- Risks/study notes: Good minimal example of standard global-address materialization.
