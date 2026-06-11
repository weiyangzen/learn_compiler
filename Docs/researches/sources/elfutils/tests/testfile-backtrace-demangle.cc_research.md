# Research: sources/elfutils/tests/testfile-backtrace-demangle.cc

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/testfile-backtrace-demangle.cc`
Purpose: tiny crashing C++ program used as a backtrace/demangling fixture. Important symbols are `cxxfunc(int)` and extern `"C"` wrapper `f()`, both marked `NOINLINE_NOCLONE`, with deliberate null-pointer write and `asm volatile("")` barriers to prevent tail-call optimization. Integration role is producing a stack where demangling and mixed C/C++ symbol names can be inspected; risk is intentional crash behavior, so it is only meaningful as a test input.
