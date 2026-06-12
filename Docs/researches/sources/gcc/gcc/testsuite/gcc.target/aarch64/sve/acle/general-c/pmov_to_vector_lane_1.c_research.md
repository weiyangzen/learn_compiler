# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/pmov_to_vector_lane_1.c

## Purpose
Validates `svpmov_lane_m`, which injects a predicate into a specific lane of an integer vector under merge semantics. It checks `sve2p1` gating, predicate argument typing, unsupported narrow element types, and lane range rules.

## Important APIs/Data Structures
Intrinsics under test: `svpmov_lane_m`.
Key SVE/SME data types: `svbool_t`, `svfloat32_t`, `svint32_t`, `svint8_t`, `svuint16_t`, `svuint32_t`, `svuint32x2_t`, `svuint64_t`, `svuint8_t`.
Local entry points: `f1`, `f2`.
Header surface: `arm_sve.h`.

## Control Flow
The first function proves the feature dependency. The second then mixes valid calls with arity errors, tuple misuse, bad merge predicates, unsupported 8-bit forms, non-constant lane expressions, and required lane ranges that start at 1 for merge forms.
The presence of multiple local functions is deliberate: different functions isolate feature gating, context requirements, or backend-only checks so that one failure mode does not mask another.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.

## Integration Points
This test hits ACLE overload resolution across vector widths, merge-policy variants, and the distinct lane ranges that apply to the `_m` forms.

## Risks
The file is sensitive to any redesign of merge-lane numbering or changes in how GCC phrases the “must be an integer constant expression” diagnostics.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
