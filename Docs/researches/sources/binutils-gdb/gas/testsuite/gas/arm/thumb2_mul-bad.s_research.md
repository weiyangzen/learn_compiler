# Research: sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_mul-bad.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_mul-bad.s`
Negative IT/multiply test showing illegal narrow conditional `mul`, illegal conditional `muls`, nonexistent 32-bit `muls`, and high-register misuse. It ensures GAS does not silently choose encodings that Thumb-2 does not actually provide.
