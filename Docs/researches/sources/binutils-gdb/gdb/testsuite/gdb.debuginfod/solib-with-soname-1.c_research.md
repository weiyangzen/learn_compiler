# Research: sources/binutils-gdb/gdb/testsuite/gdb.debuginfod/solib-with-soname-1.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.debuginfod/solib-with-soname-1.c`
Purpose: build-time-configured shared library with SONAME-version-specific globals. External macro `LIB_VERSION` selects either `library_1_var` or `library_2_var`, deliberately keeping names the same length per the comment, and `foo()` aborts to trigger a core. Integration role is testing debuginfod/GDB behavior when SONAME-selected libraries differ only subtly in debug layout.
