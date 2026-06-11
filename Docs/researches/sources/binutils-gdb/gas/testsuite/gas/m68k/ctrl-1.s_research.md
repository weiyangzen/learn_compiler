# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/ctrl-1.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/ctrl-1.s`
Purpose: control-register naming test for one RAMBAR variant set. Important symbols/config: `movec %d0,%rambar` and `%rambar0`. Dependencies/integration: checks control-register alias mapping under the selected CPU configuration. Risks/study notes: likely paired with `ctrl-2.s` to distinguish supported names.
