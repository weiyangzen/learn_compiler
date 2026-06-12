# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/medium_offset.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- Key callable units are the local test functions `foo` that express the code pattern GCC is expected to optimize or diagnose.

## Control flow
- Primary entry points: foo.
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile { target { powerpc*-*-* } } } */; /* { dg-require-effective-target lp64 } */
- Compilation behavior depends on explicit options: /* { dg-options "-O" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.

## Test/build signals
- Build mode and target scope: /* { dg-do compile { target { powerpc*-*-* } } } */; /* { dg-require-effective-target lp64 } */
- Key compiler flags: /* { dg-options "-O" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-not "\\+4611686018427387904" } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
