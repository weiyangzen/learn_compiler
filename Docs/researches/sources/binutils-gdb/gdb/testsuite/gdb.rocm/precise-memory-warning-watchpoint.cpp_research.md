# Research: sources/binutils-gdb/gdb/testsuite/gdb.rocm/precise-memory-warning-watchpoint.cpp

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/precise-memory-warning-watchpoint.cpp`
GPU watchpoint-warning test: allocates `global_ptr`, zeros it, launches a kernel that increments it 1000 times, then synchronizes and frees. The breakpoint comment before launch is the debugger anchor; dependencies are HIP allocation/memset APIs and `CHECK`.
