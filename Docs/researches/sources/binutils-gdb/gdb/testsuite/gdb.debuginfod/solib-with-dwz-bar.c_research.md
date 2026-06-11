# Research: sources/binutils-gdb/gdb/testsuite/gdb.debuginfod/solib-with-dwz-bar.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.debuginfod/solib-with-dwz-bar.c`
Purpose: shared-library component for a DWZ/debuginfod test. It includes [`solib-with-dwz-bar.h`](/home/sansha/Github/learn_compiler/sources/binutils-gdb/gdb/testsuite/gdb.debuginfod/solib-with-dwz-bar.h) and inline helper [`solib-with-dwz-common.h`](/home/sansha/Github/learn_compiler/sources/binutils-gdb/gdb/testsuite/gdb.debuginfod/solib-with-dwz-common.h), updates `bar_data` via `add_some_int`, and `bar_func` deliberately segfaults through `ptr`. Integration role is one shared object with inlined common code and a crash site.
