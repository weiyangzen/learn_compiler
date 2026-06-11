# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/pretty-array.c

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/pretty-array.c`
Purpose: tiny fixture for pretty-printing a 2D array. Key symbols: global `int nums[2][3] = {{11,12,13},{21,22,23}}` and trivial `main()`. Dependencies/integration: standalone; all test value comes from debug info and initializers. Risks/study notes: dense initializer makes row/column order and array formatting easy to validate.
