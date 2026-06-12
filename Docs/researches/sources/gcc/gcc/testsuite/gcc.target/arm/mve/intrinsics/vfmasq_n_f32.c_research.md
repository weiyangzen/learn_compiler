# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/vfmasq_n_f32.c

## Purpose
This file tests GCC's ARM MVE lowering and overload resolution for `vfmasq_n_f32`, `vfmasq` under `arm_v8_1m_mve_fp` with `"-O2"`.

## Important APIs/Data Structures
- Data types exercised: `float32x4_t`, `float32_t`.
- Intrinsic entry points: `vfmasq_n_f32`, `vfmasq`.
- `foo` returns `vfmasq_n_f32 (m1, m2, add)` from signature `float32x4_t foo(float32x4_t m1, float32x4_t m2, float32_t add)`.
- `foo1` returns `vfmasq (m1, m2, add)` from signature `float32x4_t foo1(float32x4_t m1, float32x4_t m2, float32_t add)`.
- `foo2` returns `vfmasq (m1, m2, 1.1)` from signature `float32x4_t foo2(float32x4_t m1, float32x4_t m2)`.

## Control Flow
- The file is straight-line testsuite code: include header, declare tiny wrappers, then let `dg-final` directives inspect the generated assembly.
- `foo` has no local state or branches; it forwards its parameters directly into `vfmasq_n_f32 (m1, m2, add)`.
- `foo1` has no local state or branches; it forwards its parameters directly into `vfmasq (m1, m2, add)`.
- `foo2` has no local state or branches; it forwards its parameters directly into `vfmasq (m1, m2, 1.1)`.
- Immediate/writeback forms also verify that literal operands are kept in the encoding shape expected by the regex, not expanded into a different helper sequence.

## Dependencies
- Includes `arm_mve.h` for ARM MVE vector types and intrinsic declarations.
- Uses DejaGnu effective-target gating: `dg-require-effective-target arm_v8_1m_mve_fp_ok`.
- Relies on target-specific testsuite flags: `dg-add-options arm_v8_1m_mve_fp`; `dg-additional-options "-O2"`.
- Depends on the testsuite `check-function-bodies` machinery interpreting the block comments as regexes over generated assembly.
- Wraps declarations in `extern "C"` so the same source works in C and C++ testsuite modes without mangling differences.

## Integration Points
- This source plugs into the GCC ARM MVE intrinsic testsuite, where the function bodies serve only as code-generation probes rather than runtime tests.
- Its main compiler integration point is the builtin mapping from `vfmasq_n_f32`, `vfmasq` to the expected MVE instruction form.
- The regex comment blocks integrate with final assembly scanning; representative expected lines here include `vfmas.f32	q[0-9]+, q[0-9]+, (?:ip|fp|r[0-9]+)(?:	@.*|)`.

## Risks
- the test depends on immediate or mode-specific encoding details, so changes in constant folding or builtin selection can break the expected pattern.
- overloaded aliases and constant forms are checked alongside the typed intrinsic, so name resolution and canonicalization must stay stable.
- the negative `__ARM_undef` scan guards against unsupported lowering paths; a target feature mismatch will fail late at assembly scan time.

## Test/Build Signals
- Target gate: `dg-require-effective-target arm_v8_1m_mve_fp_ok`.
- Added options: `dg-add-options arm_v8_1m_mve_fp`.
- Additional options: `dg-additional-options "-O2"`.
- Primary pass condition: `dg-final { check-function-bodies ... }` must match the emitted assembly for each helper function.
- Negative scan: assembler output must not contain `__ARM_undef`.
- Codegen signal under test: `vfmas.f32`, `q`, `r`.
