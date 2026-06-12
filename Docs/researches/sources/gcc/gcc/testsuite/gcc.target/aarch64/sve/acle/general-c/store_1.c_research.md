# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/store_1.c

## Purpose
Checks basic `svst1` store overload validation for predicate type, scalar pointer base type, and stored vector type.

## Important APIs/Data Structures
Intrinsics under test: `svst1`.
Key SVE/SME data types: `svbool_t`, `svcount_t`, `svfloat32_t`, `svint8_t`, `svuint8_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
Function `f1` walks through missing/extra arguments, bad predicate values, null and void pointers, incompatible typed pointers, and invalid non-pointer bases, while keeping valid signed-byte and float32 stores as anchors.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-std=c99`.

## Integration Points
This is core ACLE store surface coverage, with C99 pointer compatibility diagnostics coming directly from the selected typed wrappers.
The tested overloads bridge ACLE declarations to GCC pointer-type diagnostics, so both built-in selection and ordinary C type checking contribute to the observed result.

## Risks
The exact incompatible-pointer messages are compiler-version sensitive, especially for void-pointer and typed-pointer conversions.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -std=c99.
