# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/mmla_2.c

## Purpose
Confirms that the explicitly typed integer matrix multiply intrinsic `svmmla_s32` is rejected when `i8mm` is not enabled.

## Important APIs/Data Structures
Intrinsics under test: `svmmla_s32`.
Key SVE/SME data types: `svint32_t`, `svint8_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
A single call inside `f1` is compiled with only `-march=armv8.2-a+sve`, so the only acceptable outcome is the feature-missing diagnostic for `i8mm`.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-march=armv8.2-a+sve`.

## Integration Points
This is a focused ISA-gating test for the built-in registration path behind `svmmla_s32`.

## Risks
The report text is tightly coupled to the extension name emitted by GCC. If the front end starts describing the dependency differently, the expected diagnostic must move with it.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -march=armv8.2-a+sve.
