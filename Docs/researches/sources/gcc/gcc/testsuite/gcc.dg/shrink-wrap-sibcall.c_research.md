# Research: sources/gcc/gcc/testsuite/gcc.dg/shrink-wrap-sibcall.c

## Purpose
Targets shrink-wrapping decisions around prologue/epilogue placement, especially where alloca, loops, varargs, or sibling calls complicate frame setup.

## Important APIs/Data Structures
Defined functions: baz. Relevant file-scope state includes unsigned char a, b, d, f, g.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result. The visible shape includes 3 conditional checks.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Shrink-wrapping bugs tend to be target-specific and only appear when frame setup is delayed into unusual control-flow regions.

## Test/Build Signals
dg-do expects `compile`. Key options: `-O2 -g`.
