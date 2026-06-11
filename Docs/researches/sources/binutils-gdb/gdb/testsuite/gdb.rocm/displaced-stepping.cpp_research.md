# Research: sources/binutils-gdb/gdb/testsuite/gdb.rocm/displaced-stepping.cpp

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/displaced-stepping.cpp`
Simple HIP kernel `do_an_addition` writes `a + b` to device memory, with host-side malloc, kernel launch, copy-back, and asserts. Its role is a clean displaced-stepping baseline for GPU code; risks are limited to standard HIP runtime availability.
