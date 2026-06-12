# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/store_scatter64_offset_1.c

## Purpose
Checks `svst1q_scatter_offset`, the offset-based companion to the indexed 64-bit-base quadword scatter store.

## Important APIs/Data Structures
Intrinsics under test: `svst1q_scatter_offset`.
Key SVE/SME data types: `svbool_t`, `svfloat32_t`, `svfloat64_t`, `svint16_t`, `svint32_t`, `svint64_t`, `svint8_t`, `svuint16_t`, `svuint32_t`, `svuint64_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
The function mirrors the indexed variant but with offset semantics: it validates pointer bases, vector bases, scalar offsets for vector-base forms, and vector-of-64-bit offsets for pointer-base forms.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
Source-level target selection is used via `#pragma GCC target ("+sve2p1")`.
DejaGnu options further constrain the environment: `-std=c99`.

## Integration Points
This covers the offset path of the SVE2.1 quadword scatter API.
The tested overloads bridge ACLE declarations to GCC pointer-type diagnostics, so both built-in selection and ordinary C type checking contribute to the observed result.

## Risks
Like the indexed form, it is sensitive to overload-order changes because several bad operands can plausibly trigger different diagnostics.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -std=c99.
