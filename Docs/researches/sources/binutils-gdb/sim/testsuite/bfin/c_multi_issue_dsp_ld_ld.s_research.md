# Research: sources/binutils-gdb/sim/testsuite/bfin/c_multi_issue_dsp_ld_ld.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_multi_issue_dsp_ld_ld.s`
Exercises Blackfin parallel issue with DSP MAC instructions and two simultaneous loads (`||`). Important symbols are accumulators `A0/A1`, pointer/index registers (`I0/I1/P1/P2`), and mixed packed arithmetic later in the file (`+|+`, `-|-`). Integration role is pipeline/scheduler correctness: MAC results, load side effects, and register writes must all retire in the proper slots.
