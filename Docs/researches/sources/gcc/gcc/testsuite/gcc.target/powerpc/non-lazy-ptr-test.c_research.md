# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/non-lazy-ptr-test.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- Key callable units are the local test functions `f`, `pe`, `x`, `y`, `z`, `w`, `main`, `f3` that express the code pattern GCC is expected to optimize or diagnose.

## Control flow
- Primary entry points: f, pe, x, y, z, w, main, f3.
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile { target powerpc*-apple-darwin* } } */
- Compilation behavior depends on explicit options: /* { dg-options "-S" } */
- External linkage/contracts referenced from this file: `f3`.

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.
- Runtime-oriented variants also integrate with external data arrays or helper functions that must be provided consistently for the test to execute and self-check.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.

## Test/build signals
- Build mode and target scope: /* { dg-do compile { target powerpc*-apple-darwin* } } */
- Key compiler flags: /* { dg-options "-S" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-not "non_lazy_ptr" } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
