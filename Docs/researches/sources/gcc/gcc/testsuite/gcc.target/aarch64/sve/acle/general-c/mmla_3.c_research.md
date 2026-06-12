# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/mmla_3.c

## Purpose
Verifies that the overloaded integer `svmmla` form also requires `i8mm` when compiled without that extension.

## Important APIs/Data Structures
Intrinsics under test: `svmmla`.
Key SVE/SME data types: `svint32_t`, `svint8_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
The file is intentionally minimal: one generic intrinsic call in `f1` must resolve to `svmmla_s32` and then fail feature gating.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-march=armv8.2-a+sve`.

## Integration Points
This covers the path where overload resolution succeeds first and ISA validation happens afterward.

## Risks
If overload naming or feature-reporting text changes, the expected error string changes even though the gate itself still works.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -march=armv8.2-a+sve.
