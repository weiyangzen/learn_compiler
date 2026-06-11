# Research: sources/binutils-gdb/gas/testsuite/gas/mips/loc-swap-3.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/loc-swap-3.s`
Purpose: minimal `.loc` regression using `prologue_end` and a single `nop`, likely to validate exact location-state emission without extra control-flow noise. Important configuration is `.file 1 "test.cpp"` and adjacent `.loc` directives; risk is incorrect prologue-end attachment or location duplication.
