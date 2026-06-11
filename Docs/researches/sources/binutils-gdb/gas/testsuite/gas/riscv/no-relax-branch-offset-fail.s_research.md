# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/no-relax-branch-offset-fail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/no-relax-branch-offset-fail.s`
Purpose: negative range/alignment tests for `j` when relaxation is disabled. It hits upper/lower boundary overflows, label-relative forms that account for instruction size, and an odd-address `c.j` case that violates instruction alignment. Integration role is strict branch-range checking in the assembler rather than deferring to linker relaxations; risk is off-by-one acceptance.
