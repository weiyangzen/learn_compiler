# Research: sources/binutils-gdb/gas/testsuite/gas/mips/r6-reg-constraints.s

Source group: `group-000261-ba8496208b12`
Grouped report: `Docs/researches/groups/group-000261-ba8496208b12_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/r6-reg-constraints.s`
Constraint test for r6 compact branches: uses zero and nonzero GPR combinations across `blezc/bgezc/.../beqc/bnec` plus `daui`; it validates operand-class restrictions more than relocation behavior, so register-position legality is the key note.
