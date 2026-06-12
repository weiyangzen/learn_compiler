# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/mmx-packs.c

## Purpose
- Runnable target test that validates PowerPC-specific code generation or builtin behavior by executing compiled code on matching hardware or an equivalent effective target.
- Verifies x86/MMX compatibility intrinsics as implemented on PowerPC VSX/Altivec translation layers.

## Important APIs/data structures
- Compatibility intrinsics used directly: _mm_packs_pi16, _mm_packs_pi32, _mm_packs_pu16.
- Important data representations: __m64.
- Preprocessor scaffolding: NO_WARN_X86_INTRINSICS, TEST.

## Control flow
- Primary entry points: check_packs_pu16, check_packs_pi16, check_packs_pi32, TEST.
- Contains 1 explicit loop(s), which is significant because the test often relies on vectorization, alignment, or induction-variable lowering decisions.
- Runtime validation follows the usual GCC testsuite pattern: compute results, compare against expected values, and abort immediately on the first mismatch.

## Dependencies
- Direct includes: `mmintrin.h`, `mmx-check.h`
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do run } */; /* { dg-require-effective-target p8vector_hw } */
- Compilation behavior depends on explicit options: /* { dg-options "-O3 -mvsx" } */; /* { dg-additional-options "-mdejagnu-cpu=power8" { target { ! has_arch_pwr8 } } } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.

## Risks
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.
- Runtime checks abort without recovery, which is good for testsuite clarity but gives limited diagnostic context unless DEBUG paths are enabled.

## Test/build signals
- Build mode and target scope: /* { dg-do run } */; /* { dg-require-effective-target p8vector_hw } */
- Key compiler flags: /* { dg-options "-O3 -mvsx" } */; /* { dg-additional-options "-mdejagnu-cpu=power8" { target { ! has_arch_pwr8 } } } */
- A passing run requires the executable to complete without calling `abort`/`__builtin_abort`; some files print more detail only when DEBUG is enabled.
