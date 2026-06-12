# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/mulkc3-1.c

## Purpose
- Runnable target test that validates PowerPC-specific code generation or builtin behavior by executing compiled code on matching hardware or an equivalent effective target.

## Important APIs/data structures
- Key callable units are the local test functions `multiply`, `main` that express the code pattern GCC is expected to optimize or diagnose.

## Control flow
- Primary entry points: multiply, main.
- Runtime validation follows the usual GCC testsuite pattern: compute results, compare against expected values, and abort immediately on the first mismatch.

## Dependencies
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do run { target { powerpc64*-*-* && p8vector_hw } } } */
- Compilation behavior depends on explicit options: /* { dg-options "-mfloat128 -mvsx" } */; /* { dg-additional-options "-mdejagnu-cpu=power8" { target { ! has_arch_pwr8 } } } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.

## Risks
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.
- Runtime checks abort without recovery, which is good for testsuite clarity but gives limited diagnostic context unless DEBUG paths are enabled.

## Test/build signals
- Build mode and target scope: /* { dg-do run { target { powerpc64*-*-* && p8vector_hw } } } */
- Key compiler flags: /* { dg-options "-mfloat128 -mvsx" } */; /* { dg-additional-options "-mdejagnu-cpu=power8" { target { ! has_arch_pwr8 } } } */
- A passing run requires the executable to complete without calling `abort`/`__builtin_abort`; some files print more detail only when DEBUG is enabled.
