# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vsbc-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vsbc-bad.s`
Negative test for `vsbc/vsbci`, showing only `.i32` is valid and that IT conditioning is illegal while VPST has stricter rules. This keeps subtract-with-carry mnemonics from overaccepting like general arithmetic.
