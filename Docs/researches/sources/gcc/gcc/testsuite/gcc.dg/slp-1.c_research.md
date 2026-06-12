# Research: sources/gcc/gcc/testsuite/gcc.dg/slp-1.c

## Purpose
Targets straight-line vectorization in a compact aggregate computation.

## Important APIs/Data Structures
Defined functions: foo. Named aggregates struct R.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
The source records a previously fragile optimization or front-end corner case that could regress without obvious symptoms elsewhere.

## Test/Build Signals
dg-do expects `compile`. Key options: `-O2 -ftree-vectorize -fno-vect-cost-model`.
