# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/stack-checking.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/stack-checking.c`
Purpose: test backtraces with compiler-emitted stack-checking prologues. It expects compilation with `-fstack-check`, defines `small_frame`, `medium_frame` with a 16KB array, and `big_frame` with a ~512KB array, each calling `small_frame()`. Risk/study note: the source only makes sense with the specific compiler option, since the interesting part is the generated prologue shape.
