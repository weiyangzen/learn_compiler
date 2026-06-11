# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-inline-small-func.h

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-inline-small-func.h`
This header defines global `counter = 42` and inline function `callee()` that writes `counter = 0`. It is intentionally simple so inline-debug behavior can be isolated from control-flow complexity. Integration is with `dw2-inline-small-func.c`, where the header-origin line information matters. Risk/study note: the header defines a non-`static` global, so the file is for single-test compilation contexts rather than general reuse.
