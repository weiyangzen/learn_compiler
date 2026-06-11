# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/parse/global.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/global.s`
- Purpose: Regression for `$global$` expression parsing.
- Important symbols/configuration: Imports `foo,data`; key line is `addil L%foo-$global$,%r27`.
- Dependencies/integration: Specifically targets selector/expression handling around `sym-$global$`.
- Risks/study notes: Comment says “Official gas code will not accept sym-$global$,” so this file is documenting a known acceptance boundary or bug.
