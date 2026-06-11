# Research: sources/binutils-gdb/gas/testsuite/gas/mips/alnv_ps-swap.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/alnv_ps-swap.s`
Delay-slot swapping test with `alnv.ps`, especially when the shift register is `$3` or `$31`. It checks whether branch/jalr reordering logic treats this FP instruction safely in delay slots.
