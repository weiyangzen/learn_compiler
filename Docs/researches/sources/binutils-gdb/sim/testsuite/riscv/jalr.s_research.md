# Research: sources/binutils-gdb/sim/testsuite/riscv/jalr.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/riscv/jalr.s`
Purpose: regression for `jalr` read-before-write behavior when source and destination are both `a0`. The labels `bad_dest` and `good_dest` encode the hazard: an incorrect simulator that overwrites `a0` too early will land at `bad_dest`. This is a narrowly targeted but high-value integration test for execution ordering.
