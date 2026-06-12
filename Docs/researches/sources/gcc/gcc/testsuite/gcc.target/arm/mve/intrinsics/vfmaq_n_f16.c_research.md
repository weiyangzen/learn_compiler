# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/vfmaq_n_f16.c

## Purpose
This file tests GCC's ARM MVE lowering and overload resolution for `vfmaq_n_f16`, `vfmaq` under `arm_v8_1m_mve_fp` with `"-O2"`.

## Important APIs/Data Structures
- Data types exercised: `float16x8_t`, `float16_t`.
- Intrinsic entry points: `vfmaq_n_f16`, `vfmaq`.
- `foo` returns `vfmaq_n_f16 (add, m1, m2)` from signature `float16x8_t foo(float16x8_t add, float16x8_t m1, float16_t m2)`.
- `foo1` returns `vfmaq (add, m1, m2)` from signature `float16x8_t foo1(float16x8_t add, float16x8_t m1, float16_t m2)`.
- `foo2` returns `vfmaq (add, m1, 1.1)` from signature `float16x8_t foo2(float16x8_t add, float16x8_t m1)`.

## Control Flow
- The file is straight-line testsuite code: include header, declare tiny wrappers, then let `dg-final` directives inspect the generated assembly.
- `foo` has no local state or branches; it forwards its parameters directly into `vfmaq_n_f16 (add, m1, m2)`.
- `foo1` has no local state or branches; it forwards its parameters directly into `vfmaq (add, m1, m2)`.
- `foo2` has no local state or branches; it forwards its parameters directly into `vfmaq (add, m1, 1.1)`.
- Immediate/writeback forms also verify that literal operands are kept in the encoding shape expected by the regex, not expanded into a different helper sequence.

## Dependencies
- Includes `arm_mve.h` for ARM MVE vector types and intrinsic declarations.
- Uses DejaGnu effective-target gating: `dg-require-effective-target arm_v8_1m_mve_fp_ok`.
- Relies on target-specific testsuite flags: `dg-add-options arm_v8_1m_mve_fp`; `dg-additional-options "-O2"`.
- Depends on the testsuite `check-function-bodies` machinery interpreting the block comments as regexes over generated assembly.
- Wraps declarations in `extern "C"` so the same source works in C and C++ testsuite modes without mangling differences.

## Integration Points
- This source plugs into the GCC ARM MVE intrinsic testsuite, where the function bodies serve only as code-generation probes rather than runtime tests.
- Its main compiler integration point is the builtin mapping from `vfmaq_n_f16`, `vfmaq` to the expected MVE instruction form.
- The regex comment blocks integrate with final assembly scanning; representative expected lines here include `vfma.f16	q[0-9]+, q[0-9]+, (?:ip|fp|r[0-9]+)(?:	@.*|)`.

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
- Codegen signal under test: `vfma.f16`, `q`, `r`.
