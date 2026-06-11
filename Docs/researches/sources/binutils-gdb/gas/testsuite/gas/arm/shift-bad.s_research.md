# Research: sources/binutils-gdb/gas/testsuite/gas/arm/shift-bad.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/shift-bad.s`
Negative shift-syntax coverage for nested shifts such as `asr r0, r1, r2, ror #5` and invalid Thumb/unified combinations involving `ror`/`lsl` with extra shift suffixes. The file checks operand grammar and encoding selection across pre-UAL and UAL parsing paths.
