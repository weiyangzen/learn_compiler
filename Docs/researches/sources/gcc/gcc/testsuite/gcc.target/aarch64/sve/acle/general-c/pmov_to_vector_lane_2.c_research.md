# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/pmov_to_vector_lane_2.c

## Purpose
Adds narrow targeted coverage for typed `svpmov_lane_*_m` wrappers, concentrating on immediate-value bounds after feature enablement.

## Important APIs/Data Structures
Intrinsics under test: `svpmov_lane_s16_m`, `svpmov_lane_s64_m`, `svpmov_lane_u32_m`.
Key SVE/SME data types: `svbool_t`, `svint16_t`, `svint64_t`, `svuint32_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
Function `f1` avoids broad signature testing and instead sends invalid dynamic and out-of-range lane arguments to the typed intrinsics for 16-, 32-, and 64-bit vectors.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.

## Integration Points
This complements the overloaded form by checking the typed wrapper declarations in `arm_sve.h` directly.

## Risks
Typed wrappers often change diagnostic spelling when headers are regenerated, so the expected text can drift independently of the underlying built-in behavior.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
