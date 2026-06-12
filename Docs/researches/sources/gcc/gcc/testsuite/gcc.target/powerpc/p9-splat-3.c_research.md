# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p9-splat-3.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- AltiVec/VSX APIs used directly: vec_splats.
- Important data representations: vector int, vector long long, vector short, vector signed char.

## Control flow
- Primary entry points: v16qi_0a, v8hi_0a, v4si_0a, v2di_0a, v16qi_0b, v8hi_0b, v4si_0b, v2di_0b, v16qi_m1a, v8hi_m1a....
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Direct includes: `altivec.h`
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile } */; /* { dg-require-effective-target powerpc_vsx } */
- Compilation behavior depends on explicit options: /* { dg-options "-mdejagnu-cpu=power9 -mvsx -O2" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do compile } */; /* { dg-require-effective-target powerpc_vsx } */
- Key compiler flags: /* { dg-options "-mdejagnu-cpu=power9 -mvsx -O2" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler     "xxspltib"     } } */; /* { dg-final { scan-assembler     "vextsb2d"     } } */; /* { dg-final { scan-assembler     "vextsb2w"     } } */; /* { dg-final { scan-assembler     "vupk\[hl\]sb" } } */; /* { dg-final { scan-assembler-not "lxvd2x"       } } */; ...
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
