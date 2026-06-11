# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-inline-small-func.c

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-inline-small-func.c`
This is the readable source version of a minimal inline-call case: `main` calls header-defined `callee()`. Important dependency is `#include "dw2-inline-small-func.h"`, which provides the inline body and global `counter`. Integration role is to exercise source/line stepping or breakpoint placement across a tiny inline function. Study note: comments identify caller-before/call/after positions explicitly, making the line mapping contract clear.
