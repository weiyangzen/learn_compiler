# Research: sources/gcc/gcc/testsuite/g++.target/aarch64/sve/acle/general-c++/dot_1.h

## Purpose
This file is an aarch64 sve acle negative/diagnostic regression. It targets diagnostic source mapping around pragma-injected `arm_sve.h` declarations so the pragma-based `arm_sve.h` inclusion model continues to diagnose invalid C++ usage in the expected place.

## Important APIs/data structures
- GCC pragma surface: GCC system_header, GCC aarch64 "arm_sve.h" /* { dg-message "initializing argument 2" } */.

## Control flow
There is no meaningful runtime body here; the test is driven by declarations, includes, pragmas, and DejaGnu expectations.

## Dependencies
The file depends on GCC's pragma-based `arm_sve.h` injection path rather than a normal textual include.

## Integration points
- As a header fixture, the file is integrated by inclusion from a sibling `.cc` or `.c` driver rather than standing alone.

## Risks
Diagnostic wording and exact source-location matching are brittle; small parser or warning-engine refactors can require test updates without changing language semantics. The test is target- and codegen-sensitive, so backend lowering changes, register allocation differences, or ABI retuning can change the expected dump shape. System-header state can suppress diagnostics that would otherwise fire, making inclusion order and pragma placement part of the contract.

## Test/build signals
Build/test signals: 2 source lines, 1 dg-message markers.
