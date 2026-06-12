# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p8-vec-xl-xst.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- Builtin interfaces under test: __builtin_vec_xl, __builtin_vec_xst.
- AltiVec/VSX APIs used directly: vec_xl, vec_xst.
- Important data representations: vector char, vector short, vector unsigned char, vector unsigned short.

## Control flow
- Primary entry points: foo, bar, foot, bart, fool, barl, footle, bartle.
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Direct includes: `altivec.h`
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile { target { le } } } */; /* { dg-skip-if "" { powerpc*-*-darwin* } } */; /* { dg-require-effective-target powerpc_vsx } */
- Compilation behavior depends on explicit options: /* { dg-options "-mdejagnu-cpu=power8 -mvsx -O2" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do compile { target { le } } } */; /* { dg-skip-if "" { powerpc*-*-darwin* } } */; /* { dg-require-effective-target powerpc_vsx } */
- Key compiler flags: /* { dg-options "-mdejagnu-cpu=power8 -mvsx -O2" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-times "lxvd2x"   4 } } */; /* { dg-final { scan-assembler-times "stxvd2x"  4 } } */; /* { dg-final { scan-assembler-times "xxpermdi" 8 } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
