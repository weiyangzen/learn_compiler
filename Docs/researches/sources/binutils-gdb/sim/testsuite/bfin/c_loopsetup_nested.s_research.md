# Research: sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_nested.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_nested.s`
Exercises nested hardware loops using `LSETUP`, `LC0`, and `LC1` with distinct top/bottom labels. The file mixes simple nesting and reloading of loop counters from `P` registers and expressions like `P4 >> 1`, proving nested loop execution counts and instruction sequencing. Integration role is core loop-controller behavior; risk is high if you do not distinguish code between loop top/bottom labels and code that executes once after loop completion.
