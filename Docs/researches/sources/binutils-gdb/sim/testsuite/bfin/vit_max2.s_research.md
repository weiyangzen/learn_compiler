# Research: sources/binutils-gdb/sim/testsuite/bfin/vit_max2.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/vit_max2.s`
Parallel-issue safety test for `VIT_MAX`: each form executes in parallel with `W[P0] = Rx.L`, and the test only insists that the memory store still writes `0xFACE`. Its role is hazard/side-effect validation for parallel execution; it does not deeply validate the `VIT_MAX` numeric result itself.
