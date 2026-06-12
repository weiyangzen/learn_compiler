# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/store_scatter_offset_2.c

## Purpose
Checks pointer-base and vector-base `svst1_scatter_offset` forms for regular scatter stores.

## Important APIs/Data Structures
Intrinsics under test: `svst1_scatter_offset`.
Key SVE/SME data types: `svbool_t`, `svfloat16_t`, `svfloat32_t`, `svfloat64_t`, `svint16_t`, `svint32_t`, `svint64_t`, `svint8_t`, `svuint16_t`, `svuint32_t`, `svuint64_t`, `svuint8_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
The file spans pointer bases, vector bases, scalar offsets, vector offsets, and stored data widths, proving that 32-bit stores require 32-bit offset vectors while 64-bit stores require 64-bit offset vectors.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-std=c99`.

## Integration Points
This is the general offset-based scatter-store matrix for standard `svst1` stores.
The tested overloads bridge ACLE declarations to GCC pointer-type diagnostics, so both built-in selection and ordinary C type checking contribute to the observed result.

## Risks
Because pointer-base and vector-base forms share the same name, overload-priority changes can affect which mismatch gets reported for malformed calls.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -std=c99.
