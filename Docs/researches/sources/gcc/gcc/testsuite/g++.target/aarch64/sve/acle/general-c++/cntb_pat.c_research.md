# Research: sources/gcc/gcc/testsuite/g++.target/aarch64/sve/acle/general-c++/cntb_pat.c

## Purpose
This file is an aarch64 sve acle negative/diagnostic regression. It targets specific ACLE intrinsic spellings and pragma-header interactions so the pragma-based `arm_sve.h` inclusion model continues to diagnose invalid C++ usage in the expected place.

## Important APIs/data structures
- Function definitions present: test.
- Declared but externally satisfied interfaces: svcntb_pat.
- Included helper surfaces: <arm_sve.h>.

## Control flow
Executable flow is anchored by test.

## Dependencies
Direct includes: <arm_sve.h>.

## Integration points
- DejaGnu action: compile.

## Risks
Diagnostic wording and exact source-location matching are brittle; small parser or warning-engine refactors can require test updates without changing language semantics. The test is target- and codegen-sensitive, so backend lowering changes, register allocation differences, or ABI retuning can change the expected dump shape.

## Test/build signals
Build/test signals: 45 source lines, 1 dg-do markers, 20 dg-error markers.
