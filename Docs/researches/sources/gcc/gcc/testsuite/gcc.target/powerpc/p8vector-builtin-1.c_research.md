# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p8vector-builtin-1.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- Preprocessor scaffolding: SIGN_TYPE, TYPE, UNS_TYPE.

## Control flow
- Primary entry points: sign_add, sign_sub, sign_shift_left, sign_shift_right, uns_add, uns_sub, uns_shift_left, uns_shift_right.
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile { target { powerpc*-*-* } } } */; /* { dg-skip-if "" { powerpc*-*-darwin* } } */; /* { dg-require-effective-target powerpc_vsx } */
- Compilation behavior depends on explicit options: /* { dg-options "-mdejagnu-cpu=power8 -mvsx -O2 -ftree-vectorize -fvect-cost-model=dynamic -fno-unroll-loops -fno-unroll-all-loops" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do compile { target { powerpc*-*-* } } } */; /* { dg-skip-if "" { powerpc*-*-darwin* } } */; /* { dg-require-effective-target powerpc_vsx } */
- Key compiler flags: /* { dg-options "-mdejagnu-cpu=power8 -mvsx -O2 -ftree-vectorize -fvect-cost-model=dynamic -fno-unroll-loops -fno-unroll-all-loops" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-times "vaddudm" 2 } } */; /* { dg-final { scan-assembler-times "vsubudm" 2 } } */; /* { dg-final { scan-assembler-times "vsld"    2 } } */; /* { dg-final { scan-assembler-times "vsrad"   1 } } */; /* { dg-final { scan-assembler-times "vsrd"    1 } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
