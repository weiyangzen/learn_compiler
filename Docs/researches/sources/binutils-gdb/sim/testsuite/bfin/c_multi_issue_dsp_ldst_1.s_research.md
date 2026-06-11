# Research: sources/binutils-gdb/sim/testsuite/bfin/c_multi_issue_dsp_ldst_1.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_multi_issue_dsp_ldst_1.s`
Variant of the previous file that mixes MAC operations with fullword loads and stores in the parallel issue slots. The test checks that memory writes do not interfere with accumulator updates or concurrent loads. Study note: later phases intentionally read back data affected by earlier stores, so this is also a memory hazard test.
