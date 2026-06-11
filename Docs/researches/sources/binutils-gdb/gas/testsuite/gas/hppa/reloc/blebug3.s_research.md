# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/blebug3.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/blebug3.s`
- Purpose: Imported-symbol `ble` case using `%r0` base.
- Important symbols/configuration: `.import yabba,code`; `ble R%yabba(%sr4,%r0)`.
- Dependencies/integration: Exercises whether a direct `R%symbol` call form is accepted without a prior `ldil`.
- Risks/study notes: Tiny but relocation-form specific.
