# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zacas-fail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zacas-fail.s`
Purpose: negative validator test for Zacas doubleword/quadword CAS register-pair constraints. The comment says `rd and rs2 must be even`, and every case violates that. Integration role is pair-register constraint enforcement; risk is accepting misaligned register pairs that would break encoding semantics.
