# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/vector-insns-zero-imm.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/vector-insns-zero-imm.s`
Purpose: edge-case vector compare-immediate test where the immediate is zero. It covers `vmslt/vmsltu/vmsge/vmsgeu` with and without masks. Risk is zero being mishandled in alias rewrites or encoded as a special case incorrectly.
