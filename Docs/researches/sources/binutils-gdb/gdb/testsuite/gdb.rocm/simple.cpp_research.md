# Research: sources/binutils-gdb/gdb/testsuite/gdb.rocm/simple.cpp

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/simple.cpp`
Basic HIP smoke test identical in shape to `displaced-stepping.cpp`: allocate device int, launch one-item addition kernel, copy result back, print/assert `3`. It is the simplest end-to-end GPU debugging target in this subset.
