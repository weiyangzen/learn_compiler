# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/mffscrni_p9.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- Builtin interfaces under test: __builtin_set_fpscr_rn.

## Control flow
- Primary entry points: foo.
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile } */
- Compilation behavior depends on explicit options: /* { dg-options "-O2 -mdejagnu-cpu=power9" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do compile } */
- Key compiler flags: /* { dg-options "-O2 -mdejagnu-cpu=power9" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-times {\mmffscrni\M} 1 } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
