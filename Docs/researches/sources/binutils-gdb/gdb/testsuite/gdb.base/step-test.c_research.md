# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/step-test.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-test.c`
Purpose: broad stepping test covering `next`, `step`, `stepi`, `nexti`, and large-struct-by-value calls. It uses global `myglob`, `callee()`, a large `struct rhomboidal`, and `large_struct_by_value()` after initializing array contents with `memset`; `exit(0)` ends the run. Study note: comments tag exact expected stop modes, and the large struct is there to force nontrivial calling convention behavior.
