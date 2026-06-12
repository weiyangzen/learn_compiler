# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/lsbb-runnable.c

## Purpose
- Runnable target test that validates PowerPC-specific code generation or builtin behavior by executing compiled code on matching hardware or an equivalent effective target.

## Important APIs/data structures
- AltiVec/VSX APIs used directly: vec_test_lsbb_all_ones, vec_test_lsbb_all_zeros.
- Important data representations: vector bool char, vector signed char, vector unsigned char.
- Preprocessor scaffolding: ITERS.

## Control flow
- Primary entry points: test_for_zeros_uc, test_for_zeros_sc, test_for_zeros_bc, test_for_ones_sc, test_for_ones_uc, test_for_ones_bc, main.
- Contains 3 explicit loop(s), which is significant because the test often relies on vectorization, alignment, or induction-variable lowering decisions.
- Runtime validation follows the usual GCC testsuite pattern: compute results, compare against expected values, and abort immediately on the first mismatch.

## Dependencies
- Direct includes: `altivec.h`, `stdio.h`
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do run { target { power10_hw } } } */; /* { dg-do link { target { ! power10_hw } } } */; /* { dg-require-effective-target power10_ok } */
- Compilation behavior depends on explicit options: /* { dg-options "-fno-inline -mdejagnu-cpu=power10 -O2" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.

## Risks
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.
- Runtime checks abort without recovery, which is good for testsuite clarity but gives limited diagnostic context unless DEBUG paths are enabled.

## Test/build signals
- Build mode and target scope: /* { dg-do run { target { power10_hw } } } */; /* { dg-do link { target { ! power10_hw } } } */; /* { dg-require-effective-target power10_ok } */
- Key compiler flags: /* { dg-options "-fno-inline -mdejagnu-cpu=power10 -O2" } */
- A passing run requires the executable to complete without calling `abort`/`__builtin_abort`; some files print more detail only when DEBUG is enabled.
