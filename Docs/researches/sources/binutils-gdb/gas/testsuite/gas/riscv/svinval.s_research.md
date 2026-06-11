# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/svinval.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/svinval.s`
Purpose: positive coverage for Svinval/Sfence invalidation instructions, including supervisor and hypervisor forms. Important symbols are `sinval.vma`, `sfence.w.inval`, `sfence.inval.ir`, `hinval.vvma`, and `hinval.gvma`. Risk is extension gating or operand-count confusion on these fence-like instructions.
