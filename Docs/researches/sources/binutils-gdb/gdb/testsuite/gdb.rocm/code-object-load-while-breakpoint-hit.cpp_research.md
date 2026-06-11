# Research: sources/binutils-gdb/gdb/testsuite/gdb.rocm/code-object-load-while-breakpoint-hit.cpp

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/code-object-load-while-breakpoint-hit.cpp`
Split host/device test under `#ifdef DEVICE`: device side defines `kernel` calling `break_here` in a loop, host side loads a HIP module from a path, launches `kernel`, then repeatedly loads/unloads the same module. It stresses GDB handling of code-object notifications while a breakpoint is actively hit; important dependencies are HIP module APIs and `rocm-test-utils.h`’s `CHECK`.
