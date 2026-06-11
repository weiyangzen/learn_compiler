# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/fmv.x.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fmv.x.s`
Purpose: alias/canonical-name test for single-precision move instructions. It checks both old/new names (`fmv.x.w` vs `fmv.x.s`, `fmv.w.x` vs `fmv.s.x`) under `+f`. Risk is alias drift or mismatched pretty-printing between parser and disassembler.
