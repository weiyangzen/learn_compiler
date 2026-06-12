# Research: sources/gcc/gcc/testsuite/gcc.target/arm/fma.h

## Purpose
This file acts as a shared helper/header used by neighboring tests.

## Important APIs/Data Structures
Defined functions/symbol entry points: vfma32, vfms32, vfnms32, vfnma32, vfma64, vfms64, vfnms64, vfnma64.
Externally referenced calls or builtin-like entry points: fma, fmaf.

## Control Flow
Primary control flow is split across: `vfma32`, `vfms32`, `vfnms32`, `vfnma32`, `vfma64`, `vfms64`, `vfnms64`, `vfnma64`.

## Dependencies
Dependencies are mostly implicit through GCC testsuite machinery and the target options selected by surrounding tests.

## Integration Points
Sits at the boundary between libm-style APIs (`fma`, `fmaf`) and the backend patterns that should fuse them into target FMA instructions.

## Risks
The file is intentionally narrow, so it validates a specific regression signature rather than providing broad functional coverage.

## Test/Build Signals
This file is a shared helper and does not carry its own dejagnu directives; signals come from the tests that include it.
