# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/optimize-bswapdi-2.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- Preprocessor scaffolding: __const_swab64.

## Control flow
- Primary entry points: swap64_load, swap64_store.
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Direct includes: `stdint.h`
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-require-effective-target stdint_types } */; /* { dg-require-effective-target lp64 } */
- Compilation behavior depends on explicit options: /* { dg-options "-O2 -mdejagnu-cpu=power5" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.

## Test/build signals
- Build mode and target scope: /* { dg-require-effective-target stdint_types } */; /* { dg-require-effective-target lp64 } */
- Key compiler flags: /* { dg-options "-O2 -mdejagnu-cpu=power5" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-times "lwbrx" 2 } } */; /* { dg-final { scan-assembler-times "stwbrx" 2 } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
