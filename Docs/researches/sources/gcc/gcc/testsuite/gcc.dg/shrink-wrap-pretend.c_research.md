# Research: sources/gcc/gcc/testsuite/gcc.dg/shrink-wrap-pretend.c

## Purpose
Targets shrink-wrapping decisions around prologue/epilogue placement, especially where alloca, loops, varargs, or sibling calls complicate frame setup.

## Important APIs/Data Structures
Defined functions: unifi_trace. Headers pulled in: stdlib.h, stdio.h, stdarg.h. Relevant file-scope state includes int unifi_debug = 5.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result. The visible shape includes 3 conditional checks.

## Dependencies
Direct textual dependencies are stdlib.h, stdio.h, stdarg.h.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Shrink-wrapping bugs tend to be target-specific and only appear when frame setup is delayed into unusual control-flow regions.

## Test/Build Signals
dg-do expects `compile`. Key options: `-O2 -g`.
