# Research: sources/gcc/gcc/testsuite/gcc.dg/sms-2.c

## Purpose
The same test as 921011-1.c.  It can fails on gcc 4.1 due to a dfs traversal of the loops after versioning. Covers swing modulo scheduling regressions, usually by feeding the scheduler loops whose dataflow once miscompiled or crashed.

## Important APIs/Data Structures
Relevant file-scope state includes int th, h, em, nlwm, nlwS, nlw, sy; int nb.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result. The visible shape includes loop constructs (3 while) and 4 conditional checks.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
The source records a previously fragile optimization or front-end corner case that could regress without obvious symptoms elsewhere.

## Test/Build Signals
dg-do expects `compile`. Key options: `-Wno-old-style-definition -O2 -fmodulo-sched -fdump-rtl-sms`.
