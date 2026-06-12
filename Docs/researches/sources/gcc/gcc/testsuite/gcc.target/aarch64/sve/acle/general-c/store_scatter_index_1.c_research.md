# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/store_scatter_index_1.c

## Purpose
Exercises standard `svst1_scatter_index` stores across 32-bit and 64-bit data widths.

## Important APIs/Data Structures
Intrinsics under test: `svst1_scatter_index`.
Key SVE/SME data types: `svbool_t`, `svfloat16_t`, `svfloat32_t`, `svfloat64_t`, `svint16_t`, `svint32_t`, `svint64_t`, `svint8_t`, `svuint16_t`, `svuint32_t`, `svuint64_t`, `svuint8_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
The single function is a wide matrix over pointer bases, vector bases, scalar index operands, and stored element types. It verifies which index-vector widths match each stored data width and rejects float and narrow integer index vectors where they are not legal.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-std=c99`.

## Integration Points
This is a core SVE scatter-store semantic test without SVE2.1 `q` forms or non-temporal restrictions.
The tested overloads bridge ACLE declarations to GCC pointer-type diagnostics, so both built-in selection and ordinary C type checking contribute to the observed result.

## Risks
Large overload matrices are prone to diagnostic-order instability, especially when both base type and index type are wrong.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -std=c99.
