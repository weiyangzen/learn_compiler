# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/store_scatter64_index_1.c

## Purpose
Validates indexed `svst1q_scatter_index` stores for pointer bases, `svuint64_t` vector bases, scalar index operands, and data-vector typing.

## Important APIs/Data Structures
Intrinsics under test: `svst1q_scatter_index`.
Key SVE/SME data types: `svbool_t`, `svfloat32_t`, `svfloat64_t`, `svint16_t`, `svint32_t`, `svint64_t`, `svint8_t`, `svuint16_t`, `svuint32_t`, `svuint64_t`, `svuint8_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
The test enumerates bad pointer bases, bad vector-base element widths, non-scalar index values, bad data widths, and the accepted 64-bit index-vector forms for pointer-based gathers.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
Source-level target selection is used via `#pragma GCC target ("+sve2p1")`.
DejaGnu options further constrain the environment: `-std=c99`.

## Integration Points
This file exercises the most overloaded SVE2.1 `q` scatter form, where either a pointer base or a vector base is allowed and the index operand changes shape accordingly.
The tested overloads bridge ACLE declarations to GCC pointer-type diagnostics, so both built-in selection and ordinary C type checking contribute to the observed result.

## Risks
Many malformed calls can match multiple bad categories, so the specific first diagnostic may drift if overload ranking changes.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -std=c99.
