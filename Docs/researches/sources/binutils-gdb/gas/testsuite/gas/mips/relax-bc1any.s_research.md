# Research: sources/binutils-gdb/gas/testsuite/gas/mips/relax-bc1any.s

Source group: `group-000261-ba8496208b12`
Grouped report: `Docs/researches/groups/group-000261-ba8496208b12_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/relax-bc1any.s`
Relaxation stress test for `bc1any2*` and `bc1any4*`: `foo` branches to distant `bar` after `.space 0x20000`; this integrates with branch-relaxation logic, and distance forcing is the only important mechanism.
