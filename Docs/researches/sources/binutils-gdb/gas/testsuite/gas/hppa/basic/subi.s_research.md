# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/subi.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/subi.s`
- Purpose: Immediate subtract coverage for `subi` and `subio`.
- Important symbols/configuration: Uses immediate `123` with the same compare/overflow completer matrix as `sub.s`; also tests `subi,tsv`.
- Dependencies/integration: Exercises immediate-field parsing and instruction selection for subtract-immediate encodings.
- Risks/study notes: Only one immediate is used, so boundary encoding cases are not covered; useful primarily for completer acceptance on immediate forms.
