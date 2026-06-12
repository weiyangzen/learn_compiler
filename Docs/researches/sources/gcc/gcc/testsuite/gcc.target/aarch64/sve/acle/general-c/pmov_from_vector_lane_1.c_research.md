# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/pmov_from_vector_lane_1.c

## Purpose
Checks `svpmov_lane`, which extracts a predicate from a specific lane of an SVE vector. The test focuses on `sve2p1` gating, supported vector types, and lane-immediate validation.

## Important APIs/Data Structures
Intrinsics under test: `svpmov_lane`.
Key SVE/SME data types: `svbool_t`, `svfloat32_t`, `svint32_t`, `svint8_t`, `svuint16_t`, `svuint32_t`, `svuint32x2_t`, `svuint64_t`.
Local entry points: `f1`, `f2`.
Header surface: `arm_sve.h`.

## Control Flow
Before enabling `+sve2p1`, `f1` confirms the feature gate. Afterward, `f2` walks through wrong arity, wrong operand classes, non-ICE lane expressions, and element-size-dependent lane bounds.
The presence of multiple local functions is deliberate: different functions isolate feature gating, context requirements, or backend-only checks so that one failure mode does not mask another.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.

## Integration Points
This file relies on ACLE immediate-range metadata for each source width and on tuple-versus-vector classification in the overload resolver.

## Risks
The expected diagnostics encode exact lane ranges for 8-, 16-, 32-, and 64-bit sources, so any semantic change to lane numbering would need synchronized updates.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
