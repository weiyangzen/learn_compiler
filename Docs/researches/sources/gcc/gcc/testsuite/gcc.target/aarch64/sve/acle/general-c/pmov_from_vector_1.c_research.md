# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/pmov_from_vector_1.c

## Purpose
Exercises the `svpmov` family that converts ordinary SVE vectors into predicate values, with emphasis on `sve2p1` feature gating and supported source-vector classes.

## Important APIs/Data Structures
Intrinsics under test: `svpmov`.
Key SVE/SME data types: `svbool_t`, `svfloat32_t`, `svint32_t`, `svint8_t`, `svuint32_t`, `svuint32x2_t`.
Local entry points: `f1`, `f2`.
Header surface: `arm_sve.h`.

## Control Flow
Function `f1` proves the intrinsic is unavailable before `+sve2p1`. Function `f2` then checks arity, scalar misuse, tuple rejection, and the allowed signed/unsigned integer source vectors after the feature is enabled.
The presence of multiple local functions is deliberate: different functions isolate feature gating, context requirements, or backend-only checks so that one failure mode does not mask another.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.

## Integration Points
The file targets the new SVE2.1 predicate-move built-ins and the front-end logic that distinguishes vector, tuple, and predicate operands.

## Risks
As a new-extension test, it is exposed to churn in both feature spelling (`sve2p1`) and the set of supported element types.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
