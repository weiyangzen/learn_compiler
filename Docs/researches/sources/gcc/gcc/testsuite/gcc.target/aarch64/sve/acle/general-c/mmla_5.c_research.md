# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/mmla_5.c

## Purpose
Ensures the generic `svmmla` name reports the missing `f32mm` dependency when used in its FP32 form.

## Important APIs/Data Structures
Intrinsics under test: `svmmla`.
Key SVE/SME data types: `svfloat32_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
One overloaded call in `f1` is enough: the compiler must pick the FP32 form and then reject it for lack of `f32mm`.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-march=armv8.2-a+sve`.

## Integration Points
This ties together overload resolution on floating operands and feature gating for the chosen overload.

## Risks
The file depends on GCC continuing to spell the rejected overload as `svmmla_f32` in diagnostics.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -march=armv8.2-a+sve.
