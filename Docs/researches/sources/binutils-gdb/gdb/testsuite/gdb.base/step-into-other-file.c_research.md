# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/step-into-other-file.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-into-other-file.c`
Purpose: test stepping into code textually included from another file. `foo()` writes global `var` then `#include`s `step-into-other-file.h`, which contains `return 1;`; `main` returns `foo()`. Study note: debug/source attribution across textual inclusion is the key edge case.
