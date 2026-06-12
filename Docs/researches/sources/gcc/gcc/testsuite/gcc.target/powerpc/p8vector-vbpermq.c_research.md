# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p8vector-vbpermq.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- AltiVec/VSX APIs used directly: vec_extract, vec_vbpermq.
- Important data representations: vector signed char, vector unsigned char.
- Preprocessor scaffolding: OFFSET.

## Control flow
- Primary entry points: foos, foou.
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Direct includes: `altivec.h`
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile { target { powerpc*-*-* && lp64 } } } */; /* { dg-skip-if "" { powerpc*-*-darwin* } } */; /* { dg-require-effective-target powerpc_vsx } */
- Compilation behavior depends on explicit options: /* { dg-options "-O3 -mdejagnu-cpu=power8 -mvsx" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do compile { target { powerpc*-*-* && lp64 } } } */; /* { dg-skip-if "" { powerpc*-*-darwin* } } */; /* { dg-require-effective-target powerpc_vsx } */
- Key compiler flags: /* { dg-options "-O3 -mdejagnu-cpu=power8 -mvsx" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler     "vbpermq" } } */; /* { dg-final { scan-assembler     "mfvsrd"  } } */; /* { dg-final { scan-assembler-not "stfd"    } } */; /* { dg-final { scan-assembler-not "stxvd2x" } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
