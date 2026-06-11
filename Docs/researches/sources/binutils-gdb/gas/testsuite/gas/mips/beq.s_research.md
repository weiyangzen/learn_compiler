# Research: sources/binutils-gdb/gas/testsuite/gas/mips/beq.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/beq.s`
Macro-expansion and range test for `beq`/`bne`, including immediate comparisons, local/external targets, and overflowed branches that should become jumps when not R6. Important configuration is the `.space 0x20000` used to force long-range cases.
