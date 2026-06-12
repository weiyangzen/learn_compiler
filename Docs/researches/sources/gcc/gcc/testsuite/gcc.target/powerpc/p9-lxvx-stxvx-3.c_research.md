# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p9-lxvx-stxvx-3.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- Important data representations: __float128.
- Preprocessor scaffolding: SIZE.

## Control flow
- Primary entry points: do_one.
- Contains 1 explicit loop(s), which is significant because the test often relies on vectorization, alignment, or induction-variable lowering decisions.
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile } */; /* { dg-require-effective-target ppc_float128_sw } */; /* { dg-require-effective-target powerpc_vsx } */
- Compilation behavior depends on explicit options: /* { dg-options "-mdejagnu-cpu=power9 -mvsx -O3 -mfloat128" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do compile } */; /* { dg-require-effective-target ppc_float128_sw } */; /* { dg-require-effective-target powerpc_vsx } */
- Key compiler flags: /* { dg-options "-mdejagnu-cpu=power9 -mvsx -O3 -mfloat128" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler "lxvx" } } */; /* { dg-final { scan-assembler "stxvx" } } */; /* { dg-final { scan-assembler-not "lxvd2x" } } */; /* { dg-final { scan-assembler-not "stxvd2x" } } */; /* { dg-final { scan-assembler-not "xxpermdi" } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
