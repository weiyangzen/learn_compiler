# Research: sources/binutils-gdb/gdb/testsuite/gdb.rocm/multi-inferior-gpu.cpp

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/multi-inferior-gpu.cpp`
Spawns one child process per detected GPU: parent uses `hipGetDeviceCount`, forks/execs self with a device index argument, and children call `hipSetDevice`, launch `kern`, and synchronize. Important symbols are `parent`, `child`, and the use of `CHECK`; the main study point is multi-inferior GPU runtime separation across processes.
