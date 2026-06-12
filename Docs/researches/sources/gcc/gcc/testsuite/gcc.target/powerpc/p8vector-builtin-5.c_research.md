# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p8vector-builtin-5.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- AltiVec/VSX APIs used directly: vec_eqv, vec_nand, vec_orc.
- Important data representations: vector double, vector float, vector int, vector long long, vector short, vector signed char, vector unsigned char, vector unsigned int, vector unsigned long long, vector unsigned short.
- Preprocessor scaffolding: ALIGN, ATTR_ALIGN, DOIT, DOIT_FLOAT, SIZE.

## Control flow
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Direct includes: `altivec.h`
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
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-times "xxleqv"  18 } } */; /* { dg-final { scan-assembler-times "xxlnand" 26 } } */; /* { dg-final { scan-assembler-times "xxlorc"  26 } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
