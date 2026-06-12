# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p8vector-int128-2.c

## Purpose
- Runnable target test that validates PowerPC-specific code generation or builtin behavior by executing compiled code on matching hardware or an equivalent effective target.

## Important APIs/data structures
- AltiVec/VSX APIs used directly: vec_vadduqm.
- Important data representations: vector long long.
- Preprocessor scaffolding: HI_WORD, LO_WORD, S_TYPE, UNUSED, V_TYPE.

## Control flow
- Primary entry points: compare, convert_via_mem, main.
- Contains 1 explicit loop(s), which is significant because the test often relies on vectorization, alignment, or induction-variable lowering decisions.
- Runtime validation follows the usual GCC testsuite pattern: compute results, compare against expected values, and abort immediately on the first mismatch.

## Dependencies
- Direct includes: `stddef.h`, `stdlib.h`, `altivec.h`, `stdio.h`
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do run } */; /* { dg-skip-if "" { powerpc*-*-darwin* } } */; /* { dg-require-effective-target p8vector_hw } */; /* { dg-require-effective-target int128 } */
- Compilation behavior depends on explicit options: /* { dg-options "-mdejagnu-cpu=power8 -O2" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.

## Risks
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.
- Runtime checks abort without recovery, which is good for testsuite clarity but gives limited diagnostic context unless DEBUG paths are enabled.

## Test/build signals
- Build mode and target scope: /* { dg-do run } */; /* { dg-skip-if "" { powerpc*-*-darwin* } } */; /* { dg-require-effective-target p8vector_hw } */; /* { dg-require-effective-target int128 } */
- Key compiler flags: /* { dg-options "-mdejagnu-cpu=power8 -O2" } */
- A passing run requires the executable to complete without calling `abort`/`__builtin_abort`; some files print more detail only when DEBUG is enabled.
