# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/step-through-epilogue.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-through-epilogue.c`
Purpose: verify stepping through function epilogues. `multiply` and `square` are tiny functions with comments marking epilogue lines, and `main` exercises direct and nested calls. Study note: important for debuggers that otherwise skip or misattribute return-sequence instructions.
