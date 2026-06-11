# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/rtld-step-nodebugsym.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/rtld-step-nodebugsym.c`
Purpose: runtime-loader stepping case with a libc call present. `main` prints `"hello world"` via `printf`, which ensures symbol resolution through shared libraries while remaining tiny. Risk/study note: useful for distinguishing loader stepping from user-symbol/debug-symbol availability.
