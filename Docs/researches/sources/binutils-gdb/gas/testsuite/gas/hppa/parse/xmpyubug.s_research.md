# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/parse/xmpyubug.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/xmpyubug.s`
- Purpose: Negative/acceptance boundary test for illegal format selectors on `xmpyu`.
- Important symbols/configuration: Tries `xmpyu,sgl`, `xmpyu,dbl`, `xmpyu,quad`.
- Dependencies/integration: Targets opcode-specific completer validation.
- Risks/study notes: Comment says `xmpyu` has no format selector, so this likely expects rejection diagnostics.
