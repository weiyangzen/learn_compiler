# Research: sources/binutils-gdb/gas/testsuite/gas/arm/reg-alias.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/reg-alias.s`
Uses `.req` to create case-sensitive aliases `MMUPurgeTLBReg` and `MMUCP`, then emits `MCR` using those aliases. The file validates alias lookup, coprocessor/register alias substitution, and preservation of case sensitivity; the padding `nop`s keep object-format differences from obscuring the test.
