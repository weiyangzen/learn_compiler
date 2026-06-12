# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p9-sign_extend-runnable.c

## Purpose
- Runnable target test that validates PowerPC-specific code generation or builtin behavior by executing compiled code on matching hardware or an equivalent effective target.

## Important APIs/data structures
- AltiVec/VSX APIs used directly: vec_signexti, vec_signextll.
- Important data representations: vector signed char, vector signed int, vector signed long long, vector signed short int.
- Preprocessor scaffolding: DEBUG.

## Control flow
- Primary entry points: main.
- Contains 5 explicit loop(s), which is significant because the test often relies on vectorization, alignment, or induction-variable lowering decisions.
- Runtime validation follows the usual GCC testsuite pattern: compute results, compare against expected values, and abort immediately on the first mismatch.
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Direct includes: `altivec.h`, `stdio.h`, `stdlib.h`
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do run { target { *-*-linux* && { lp64 && p9vector_hw } } } } */
- Compilation behavior depends on explicit options: /* { dg-options "-O2 -mdejagnu-cpu=power9 -mvsx -save-temps" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Endianness-sensitive expectations can fail if the effective target or builtin semantics differ between big-endian and little-endian PowerPC configurations.
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.
- Runtime checks abort without recovery, which is good for testsuite clarity but gives limited diagnostic context unless DEBUG paths are enabled.

## Test/build signals
- Build mode and target scope: /* { dg-do run { target { *-*-linux* && { lp64 && p9vector_hw } } } } */
- Key compiler flags: /* { dg-options "-O2 -mdejagnu-cpu=power9 -mvsx -save-temps" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-times {\mvextsb2w\M} 1 } } */; /* { dg-final { scan-assembler-times {\mvextsb2d\M} 1 } } */; /* { dg-final { scan-assembler-times {\mvextsh2w\M} 1 } } */; /* { dg-final { scan-assembler-times {\mvextsh2d\M} 1 } } */; /* { dg-final { scan-assembler-times {\mvextsw2d\M} 1 } } */
- A passing run requires the executable to complete without calling `abort`/`__builtin_abort`; some files print more detail only when DEBUG is enabled.
