# Research: sources/binutils-gdb/gdb/testsuite/gdb.rocm/watchpoint-at-end-of-shader.cpp

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/watchpoint-at-end-of-shader.cpp`
Kernel `set_val` writes one integer; host allocates device memory, performs an initializing dispatch, then a second dispatch at a marked line before syncing. Purpose is to catch watchpoint handling when the watched write occurs near kernel termination.
