# Research: sources/gcc/gcc/testsuite/g++.target/aarch64/sve/acle/general-c++/func_redef_5.c

## Purpose
This file is an aarch64 sve acle negative/diagnostic regression. It targets collisions between user functions and SVE ACLE builtin entry points so the pragma-based `arm_sve.h` inclusion model continues to diagnose invalid C++ usage in the expected place.

## Important APIs/data structures
- Function definitions present: f.
- Declared but externally satisfied interfaces: svadd_u8_x.
- GCC pragma surface: GCC aarch64 "arm_sve.h".

## Control flow
Executable flow is anchored by f. Visible control constructs include 2 return.

## Dependencies
The file depends on GCC's pragma-based `arm_sve.h` injection path rather than a normal textual include.

## Integration points
- DejaGnu action: compile.

## Risks
The test is target- and codegen-sensitive, so backend lowering changes, register allocation differences, or ABI retuning can change the expected dump shape.

## Test/build signals
Build/test signals: 16 source lines, 1 dg-do markers.
