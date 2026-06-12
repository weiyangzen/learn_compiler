# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p9-novsx.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- Key callable units are the local test functions `f1`, `f2` that express the code pattern GCC is expected to optimize or diagnose.

## Control flow
- Primary entry points: f1, f2.
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile } */; /* { dg-require-effective-target powerpc_altivec } */
- Compilation behavior depends on explicit options: /* { dg-options "-mdejagnu-cpu=power9 -mvsx -mno-vsx -O1" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do compile } */; /* { dg-require-effective-target powerpc_altivec } */
- Key compiler flags: /* { dg-options "-mdejagnu-cpu=power9 -mvsx -mno-vsx -O1" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-times "lvx %?v?2,%?r?3" 1 } } */; /* { dg-final { scan-assembler-times "stvx %?v?2,%?r?3" 1 } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
