# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/mmla_7.c

## Purpose
Validates that generic `svmmla` resolves to and rejects the FP64 form when `f64mm` is not enabled.

## Important APIs/Data Structures
Intrinsics under test: `svmmla`.
Key SVE/SME data types: `svfloat64_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
A single overloaded call in `f1` should reach the FP64 overload and then trigger the missing-extension diagnostic.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-march=armv8.2-a+sve`.

## Integration Points
It covers the interaction between generic ACLE naming and the backend feature gate for FP64 matrix multiply.

## Risks
Like the other minimal MMLA gate tests, it is sensitive to changes in diagnostic wording rather than algorithmic behavior.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -march=armv8.2-a+sve.
