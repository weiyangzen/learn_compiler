# Research: sources/binutils-gdb/gdb/testsuite/gdb.debuginfod/corefile-mapped-file-2.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.debuginfod/corefile-mapped-file-2.c`
Purpose: shared-library side of the mapped-file test. Global `volatile int *library_ptr = (int *) POINTER_VALUE;` depends on externally supplied macro `POINTER_VALUE`, and `foo()` dereferences it. Risk/study note: runtime behavior depends entirely on the harness choosing an address mapped in the core scenario.
