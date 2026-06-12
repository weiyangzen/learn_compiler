# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/prefetch_gather_offset_3.c

## Purpose
Adds typed-wrapper coverage for `svprfb_gather_s32offset`, focusing on the prefetch-op immediate contract.

## Important APIs/Data Structures
Intrinsics under test: `svprfb_gather_s32offset`.
Key SVE/SME data types: `enum svprfop`, `svbool_t`, `svint32_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
The function uses one legal offset vector and varies only the `svprfop` argument between a non-ICE variable and boundary constants.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-std=c99`.

## Integration Points
This directly tests the typed wrapper declaration rather than generic overload resolution.
The tested overloads bridge ACLE declarations to GCC pointer-type diagnostics, so both built-in selection and ordinary C type checking contribute to the observed result.

## Risks
Low functional risk, high diagnostic-string sensitivity.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -std=c99.
