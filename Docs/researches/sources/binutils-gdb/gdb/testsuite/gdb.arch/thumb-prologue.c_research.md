# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/thumb-prologue.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/thumb-prologue.c`
Purpose: large ARM Thumb prologue/unwinder testcase encoded mostly as inline assembly blocks. Important routines are `tpcs_frame`, `tpcs_frame_1`, `switch_stack_to_same`, `switch_stack_to_other`, and `write_sp`; integration role is stressing frame analysis with `-mtpcs-frame`-style FP use, explicit saved-register shuffling, and direct `sp` writes.
