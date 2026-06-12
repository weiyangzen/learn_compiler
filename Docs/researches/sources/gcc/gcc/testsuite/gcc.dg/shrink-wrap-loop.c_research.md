# Research: sources/gcc/gcc/testsuite/gcc.dg/shrink-wrap-loop.c

## Purpose
Targets shrink-wrapping decisions around prologue/epilogue placement, especially where alloca, loops, varargs, or sibling calls complicate frame setup.

## Important APIs/Data Structures
Defined functions: test.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result. The visible shape includes loop constructs (1 for) and 1 conditional checks.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration with the testsuite includes a post-build phase where `dg-final` checks compiler dumps or harness-produced execution results.

## Risks
Shrink-wrapping bugs tend to be target-specific and only appear when frame setup is delayed into unusual control-flow regions.

## Test/Build Signals
dg-do expects `compile`. Key options: `-O2 -fdump-rtl-pro_and_epilogue`. Observed test signals include `scan-rtl-dump`.
