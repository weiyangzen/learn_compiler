# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/restore.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/restore.c`
Purpose: stress GDB’s `return` command and saved-register recovery across nested stack frames. Important symbols are `increment`, generated `callee0..5`, `caller1..5`, and `driver`; the `register` locals plus “prologue” comments create predictable frames/register use, with only `stdio.h` as a dependency. Risk/study note: behavior is compiler-sensitive because `register` and frame layout are optimization-dependent, and the generated block is meant to stay mechanically regenerated.
