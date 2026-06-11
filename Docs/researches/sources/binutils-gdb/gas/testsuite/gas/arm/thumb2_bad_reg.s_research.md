# Research: sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_bad_reg.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_bad_reg.s`
Massive negative Thumb-2 operand-validation matrix for special-register misuse (`r13`/`sp`, `r15`/`pc`) across arithmetic, bitfield ops, branches, system ops, multiply/long-multiply, saturating ops, pack/unpack, table branches, and many DSP instructions. Its integration role is to keep special-register rules enforced consistently across the full Thumb-2 opcode surface.
