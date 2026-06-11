# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-faminmax.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-faminmax.s`
Positive encoding test for `famax`/`famin` across `.h/.s/.d`, multiple predicates, boundary registers, valid `movprfx` fusion patterns, and reserved-encoding probes via `.inst 0x650e9d25` and `.inst 0x650f9d25`. It integrates with the AArch64 opcode encoder/decoder; the reserved `.inst` cases are there to ensure disassembly/validation does not silently accept `sz==00`.
