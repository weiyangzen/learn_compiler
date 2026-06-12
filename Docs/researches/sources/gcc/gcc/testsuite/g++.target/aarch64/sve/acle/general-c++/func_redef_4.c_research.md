# Research: sources/gcc/gcc/testsuite/g++.target/aarch64/sve/acle/general-c++/func_redef_4.c

## Purpose
This file is an aarch64 sve acle negative/diagnostic regression. It targets collisions between user functions and SVE ACLE builtin entry points so the pragma-based `arm_sve.h` inclusion model continues to diagnose invalid C++ usage in the expected place.

## Important APIs/data structures
- GCC pragma surface: GCC aarch64 "arm_sve.h".

## Control flow
There is no meaningful runtime body here; the test is driven by declarations, includes, pragmas, and DejaGnu expectations. Visible control constructs include 1 for.

## Dependencies
The file depends on GCC's pragma-based `arm_sve.h` injection path rather than a normal textual include.

## Integration points
- DejaGnu action: compile.

## Risks
The test is target- and codegen-sensitive, so backend lowering changes, register allocation differences, or ABI retuning can change the expected dump shape.

## Test/build signals
Build/test signals: 10 source lines, 1 dg-do markers.
