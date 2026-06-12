# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/storexn_1.c

## Purpose
Exercises multi-vector `svst1` tuple stores under SME2, especially the distinction between `svcount_t` predicates for tuple operations and `svbool_t` predicates for single-vector operations.

## Important APIs/Data Structures
Intrinsics under test: `svst1`.
Key SVE/SME data types: `svbool_t`, `svboolx2_t`, `svcount_t`, `svfloat32x4_t`, `svint8_t`, `svint8x2_t`, `svint8x3_t`, `svuint8_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
Function `f1` tries single-vector and tuple-vector stores under both predicate classes, checks unsupported tuple arities, invalid pointer bases, and the accepted x2/x4 tuple store shapes in streaming mode.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-std=c99`.
Function attributes are part of semantic validity here: `__arm_streaming`.

## Integration Points
This test spans SVE/SME tuple store declarations, `svcount_t`, `svboolx2_t`, and the streaming function attribute.
The tested overloads bridge ACLE declarations to GCC pointer-type diagnostics, so both built-in selection and ordinary C type checking contribute to the observed result.
Function-level SME attributes participate directly in overload legality, which makes this file a cross-check between front-end attribute analysis and intrinsic validation.

## Risks
Tuple-store APIs are relatively specialized, so ABI or predicate-model changes could invalidate several assumptions at once.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -std=c99.
