# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/mmla_6.c

## Purpose
Checks that `svmmla_f64` is feature-gated behind `f64mm`.

## Important APIs/Data Structures
Intrinsics under test: `svmmla_f64`.
Key SVE/SME data types: `svfloat64_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
The single call in `f1` compiles under plain SVE and is expected to fail solely because `f64mm` is absent.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-march=armv8.2-a+sve`.

## Integration Points
This is the direct typed-form counterpart to the overloaded FP64 tests.

## Risks
The test is narrow and mostly exposed to diagnostic-string drift around the feature name.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -march=armv8.2-a+sve.
