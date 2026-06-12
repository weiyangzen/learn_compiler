# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/store_2.c

## Purpose
Validates `svst1_vnum`, the store form with an explicit vector-number displacement.

## Important APIs/Data Structures
Intrinsics under test: `svst1_vnum`.
Key SVE/SME data types: `svbool_t`, `svcount_t`, `svfloat32_t`, `svint8_t`, `svuint8_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
The function checks the extra `vnum` argument for scalar integer typing, then replays the base-pointer and data-vector compatibility checks from `store_1.c` against the `vnum` overloads.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-std=c99`.

## Integration Points
This file exercises both ACLE overload resolution and ordinary C integer-versus-pointer diagnostics on the `vnum` operand.
The tested overloads bridge ACLE declarations to GCC pointer-type diagnostics, so both built-in selection and ordinary C type checking contribute to the observed result.

## Risks
The pointer-to-integer diagnostic for `vnum` is target- and warning-text-sensitive, so minor compiler wording changes can require updates.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -std=c99.
