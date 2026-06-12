# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/store_scatter_offset_1.c

## Purpose
Validates the compact vector-base-only `svst1_scatter` form.

## Important APIs/Data Structures
Intrinsics under test: `svst1_scatter`.
Key SVE/SME data types: `svbool_t`, `svfloat16_t`, `svfloat32_t`, `svfloat64_t`, `svint16_t`, `svint32_t`, `svint64_t`, `svint8_t`, `svuint16_t`, `svuint32_t`, `svuint64_t`, `svuint8_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
The function checks arity, predicate and scalar misuse, required unsigned vector-base widths, and which stored data widths are accepted for 32-bit versus 64-bit vector bases.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-std=c99`.

## Integration Points
This is the simplest scatter-store surface, covering only vector-base addressing rather than pointer-based offset vectors.
The tested overloads bridge ACLE declarations to GCC pointer-type diagnostics, so both built-in selection and ordinary C type checking contribute to the observed result.

## Risks
If GCC later permits additional base widths or scalar conversions, several current negative cases will need revision.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -std=c99.
