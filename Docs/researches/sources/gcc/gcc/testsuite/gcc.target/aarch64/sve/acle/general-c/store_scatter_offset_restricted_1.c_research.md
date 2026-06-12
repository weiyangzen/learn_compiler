# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/store_scatter_offset_restricted_1.c

## Purpose
Validates restricted/non-temporal offset-based scatter stores via `svstnt1_scatter_offset` under SVE2.

## Important APIs/Data Structures
Intrinsics under test: `svstnt1_scatter_offset`.
Key SVE/SME data types: `svbool_t`, `svfloat16_t`, `svfloat32_t`, `svfloat64_t`, `svint16_t`, `svint32_t`, `svint64_t`, `svint8_t`, `svuint16_t`, `svuint32_t`, `svuint64_t`, `svuint8_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
The test mirrors `store_scatter_offset_2.c` but confirms the extra restrictions for `svstnt1_*`, including the explicit rejection of sign-extended 32-bit offsets in some 32-bit store paths.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
Source-level target selection is used via `#pragma GCC target ("arch=armv8.2-a+sve2")`.
DejaGnu options further constrain the environment: `-std=c99`.

## Integration Points
This file checks the specialized non-temporal scatter API rather than the fully general `svst1` surface.
The tested overloads bridge ACLE declarations to GCC pointer-type diagnostics, so both built-in selection and ordinary C type checking contribute to the observed result.

## Risks
The restrictions themselves are the point of the test, so any architectural relaxation of offset rules will require deliberate updates.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -std=c99.
