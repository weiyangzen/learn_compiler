# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p9-dimode1.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- Key callable units are the local test functions `p9_zero`, `p9_plus_1`, `p9_minus_1` that express the code pattern GCC is expected to optimize or diagnose.

## Control flow
- Primary entry points: p9_zero, p9_plus_1, p9_minus_1.
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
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
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler     {\mxxspltib\M} } } */; /* { dg-final { scan-assembler-not {\mmtvsr}      } } */; /* { dg-final { scan-assembler-not {\mlfd\M}      } } */; /* { dg-final { scan-assembler-not {\mld\M}       } } */; /* { dg-final { scan-assembler-not {\mlxsd\M}     } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
