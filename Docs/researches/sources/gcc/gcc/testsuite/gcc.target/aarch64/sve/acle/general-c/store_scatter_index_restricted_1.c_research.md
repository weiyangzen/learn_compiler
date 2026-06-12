# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/store_scatter_index_restricted_1.c

## Purpose
Checks non-temporal/restricted indexed scatter stores via `svstnt1_scatter_index` under SVE2.

## Important APIs/Data Structures
Intrinsics under test: `svstnt1_scatter_index`.
Key SVE/SME data types: `svbool_t`, `svfloat16_t`, `svfloat32_t`, `svfloat64_t`, `svint16_t`, `svint32_t`, `svint64_t`, `svint8_t`, `svuint16_t`, `svuint32_t`, `svuint64_t`, `svuint8_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
The file reuses the standard scatter-index structure but verifies the stricter rule set for `svstnt1_*`, including the requirement that 32-bit stores use a vector base plus scalar index rather than every combination allowed by `svst1_scatter_index`.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
Source-level target selection is used via `#pragma GCC target ("arch=armv8.2-a+sve2")`.
DejaGnu options further constrain the environment: `-std=c99`.

## Integration Points
This targets the restricted/non-temporal scatter family introduced under SVE2 and its narrower legality matrix.
The tested overloads bridge ACLE declarations to GCC pointer-type diagnostics, so both built-in selection and ordinary C type checking contribute to the observed result.

## Risks
These forms intentionally accept fewer combinations than normal scatter stores, so any API expansion would invalidate several negative cases at once.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -std=c99.
