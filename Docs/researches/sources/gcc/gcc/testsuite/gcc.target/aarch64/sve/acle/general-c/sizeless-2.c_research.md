# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/sizeless-2.c

## Purpose
Re-runs the sizeless-type language test under `-msve-vector-bits=256` to confirm that fixing the vector length changes initializer behavior and warning counts without changing the core sizeless restrictions.

## Important APIs/Data Structures
Key SVE/SME data types: `svbool_t`, `svint16_t`, `svint32_t`, `svint8_t`.
Local entry points: `statements`, `new_style_param`, `good_return_sve_sc`, `bad_return_sve_sc`.
Header surface: `arm_sve.h`.

## Control Flow
The structure matches `sizeless-1.c`, but the expected outcomes differ in places where a concrete 256-bit lane count matters, such as explicit vector initializers and `svbool_t` initializer lengths. The same `statements` function and parameter/return probes are reused to contrast front-end behavior under a fixed VLS configuration.
The presence of multiple local functions is deliberate: different functions isolate feature gating, context requirements, or backend-only checks so that one failure mode does not mask another.
There are no ACLE intrinsic calls to sequence here; the compiler front end or backend is being tested through ordinary C constructs, inline asm constraints, or macro-generated type checks instead.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-std=gnu99 -msve-vector-bits=256`.

## Integration Points
This file links the C front end, `arm_sve_vector_bits` semantics, and sizeless-type rules. It is effectively a differential test against `sizeless-1.c` for the fixed-256-bit mode.

## Risks
Any change to how GCC models fixed SVE vector bit sizes will ripple through initializer-size warnings here. The file is also warning-sensitive, not just error-sensitive.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
Explicit options: -std=gnu99 -msve-vector-bits=256.
