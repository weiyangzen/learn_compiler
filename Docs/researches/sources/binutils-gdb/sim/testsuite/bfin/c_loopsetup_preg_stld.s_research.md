# Research: sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_preg_stld.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_preg_stld.s`
Combines hardware loops with memory streaming and MAC accumulation. `I0/I1/I2/I3` walk `DATA0`/`DATA1`, loop bodies perform parallel loads/stores plus accumulator updates, and later checks validate both memory traversal and arithmetic results. Integration role is broader pipeline coverage: loop control, address updates, load/store ordering, and DSP accumulators all at once.
