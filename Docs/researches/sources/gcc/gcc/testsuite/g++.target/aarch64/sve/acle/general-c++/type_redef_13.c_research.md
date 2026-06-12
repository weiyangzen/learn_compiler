# Research: sources/gcc/gcc/testsuite/g++.target/aarch64/sve/acle/general-c++/type_redef_13.c

## Purpose
This file is an aarch64 sve acle negative/diagnostic regression. It targets name collisions between user declarations and SVE ACLE typedefs so the pragma-based `arm_sve.h` inclusion model continues to diagnose invalid C++ usage in the expected place.

## Important APIs/data structures
- Important data structures or typedef names: svint8x2_t.
- GCC pragma surface: GCC aarch64 "arm_sve.h" /* { dg-error {conflicting declaration 'typedef struct svint8x2_t svint8x2_t'} } */.

## Control flow
There is no meaningful runtime body here; the test is driven by declarations, includes, pragmas, and DejaGnu expectations.

## Dependencies
The file depends on GCC's pragma-based `arm_sve.h` injection path rather than a normal textual include.

## Integration points
- DejaGnu action: compile.

## Risks
Diagnostic wording and exact source-location matching are brittle; small parser or warning-engine refactors can require test updates without changing language semantics. The test is target- and codegen-sensitive, so backend lowering changes, register allocation differences, or ABI retuning can change the expected dump shape.

## Test/build signals
Build/test signals: 5 source lines, 1 dg-do markers, 1 dg-error markers.
