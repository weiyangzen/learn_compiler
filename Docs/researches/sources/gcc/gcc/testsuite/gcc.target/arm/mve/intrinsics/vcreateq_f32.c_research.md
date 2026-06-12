# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/vcreateq_f32.c

## Purpose
This file tests GCC's ARM MVE lowering for `vcreateq_f32` under `arm_v8_1m_mve_fp` with `"-O2"`.

## Important APIs/Data Structures
- Data types exercised: `float32x4_t`, `uint64_t`.
- Intrinsic entry points: `vcreateq_f32`.
- `foo` returns `vcreateq_f32 (a, b)` from signature `float32x4_t foo(uint64_t a, uint64_t b)`.
- `foo1` returns `vcreateq_f32 (1, 1)` from signature `float32x4_t foo1()`.

## Control Flow
- The file is straight-line testsuite code: include header, declare tiny wrappers, then let `dg-final` directives inspect the generated assembly.
- `foo` has no local state or branches; it forwards its parameters directly into `vcreateq_f32 (a, b)`.
- `foo1` has no local state or branches; it forwards its parameters directly into `vcreateq_f32 (1, 1)`.

## Dependencies
- Includes `arm_mve.h` for ARM MVE vector types and intrinsic declarations.
- Uses DejaGnu effective-target gating: `dg-require-effective-target arm_v8_1m_mve_fp_ok`.
- Relies on target-specific testsuite flags: `dg-add-options arm_v8_1m_mve_fp`; `dg-additional-options "-O2"`.
- Depends on the testsuite `check-function-bodies` machinery interpreting the block comments as regexes over generated assembly.
- Wraps declarations in `extern "C"` so the same source works in C and C++ testsuite modes without mangling differences.

## Integration Points
- This source plugs into the GCC ARM MVE intrinsic testsuite, where the function bodies serve only as code-generation probes rather than runtime tests.
- Its main compiler integration point is the builtin mapping from `vcreateq_f32` to the expected MVE instruction form.
- The regex comment blocks integrate with final assembly scanning; representative expected lines here include `vmov q[0-9+]\[2\], q[0-9+]\[0\], r0, r2`, `vmov q[0-9+]\[3\], q[0-9+]\[1\], r1, r3`, `vmov q[0-9+]\[2\], q[0-9+]\[0\], r[0-9+], r[0-9+]`.

## Risks
- overloaded aliases and constant forms are checked alongside the typed intrinsic, so name resolution and canonicalization must stay stable.
- the negative `__ARM_undef` scan guards against unsupported lowering paths; a target feature mismatch will fail late at assembly scan time.

## Test/Build Signals
- Target gate: `dg-require-effective-target arm_v8_1m_mve_fp_ok`.
- Added options: `dg-add-options arm_v8_1m_mve_fp`.
- Additional options: `dg-additional-options "-O2"`.
- Primary pass condition: `dg-final { check-function-bodies ... }` must match the emitted assembly for each helper function.
- Negative scan: assembler output must not contain `__ARM_undef`.
- Codegen signal under test: `vmov`, `q`, `r0`, `r2`, `r1`, `r3`, `r`.
