# Research: sources/gcc/gcc/testsuite/g++.target/aarch64/sve/acle/general-c++/func_redef_1.c

## Purpose
This file is an aarch64 sve acle negative/diagnostic regression. It targets collisions between user functions and SVE ACLE builtin entry points so the pragma-based `arm_sve.h` inclusion model continues to diagnose invalid C++ usage in the expected place.

## Important APIs/data structures
- GCC pragma surface: GCC aarch64 "arm_sve.h" /* { dg-error {'svuint8_t svadd_n_u8_x\(svbool_t, svuint8_t, [^)\n]*\)' redeclared as different kind of entity} } */.

## Control flow
There is no meaningful runtime body here; the test is driven by declarations, includes, pragmas, and DejaGnu expectations.

## Dependencies
The file depends on GCC's pragma-based `arm_sve.h` injection path rather than a normal textual include.

## Integration points
- DejaGnu action: compile.

## Risks
Diagnostic wording and exact source-location matching are brittle; small parser or warning-engine refactors can require test updates without changing language semantics. The test is target- and codegen-sensitive, so backend lowering changes, register allocation differences, or ABI retuning can change the expected dump shape.

## Test/build signals
Build/test signals: 5 source lines, 1 dg-do markers, 1 dg-error markers, 1 dg-message markers.
