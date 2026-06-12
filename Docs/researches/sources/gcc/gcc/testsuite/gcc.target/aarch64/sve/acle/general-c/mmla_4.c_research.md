# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/mmla_4.c

## Purpose
Checks that the explicit floating-point matrix multiply intrinsic `svmmla_f32` is unavailable without `f32mm`.

## Important APIs/Data Structures
Intrinsics under test: `svmmla_f32`.
Key SVE/SME data types: `svfloat32_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
Function `f1` contains a single call under plain SVE, forcing GCC to emit the missing-extension diagnostic.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-march=armv8.2-a+sve`.

## Integration Points
The test isolates feature gating for the typed FP32 form rather than generic overload resolution.

## Risks
Only the ISA gate is tested here; wording or extension alias changes are the main source of churn.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -march=armv8.2-a+sve.
