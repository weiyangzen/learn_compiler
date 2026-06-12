# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/mod-1.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- Key callable units are the local test functions `ismod`, `lsmod`, `iumod`, `lumod` that express the code pattern GCC is expected to optimize or diagnose.

## Control flow
- Primary entry points: ismod, lsmod, iumod, lumod.
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile { target { powerpc*-*-* && lp64 } } } */; /* { dg-require-effective-target powerpc_p9modulo_ok } */
- Compilation behavior depends on explicit options: /* { dg-options "-mdejagnu-cpu=power9 -O2" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do compile { target { powerpc*-*-* && lp64 } } } */; /* { dg-require-effective-target powerpc_p9modulo_ok } */
- Key compiler flags: /* { dg-options "-mdejagnu-cpu=power9 -O2" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-times {\mmodsw\M} 1 { xfail *-*-* } } } */; /* { dg-final { scan-assembler-times {\mmodsd\M} 1 { xfail *-*-* } } } */; /* { dg-final { scan-assembler-times {\mmoduw\M} 1 { xfail *-*-* } } } */; /* { dg-final { scan-assembler-times {\mmodud\M} 1 { xfail *-*-* } } } */; /* { dg-final { scan-assembler-not   {\mmullw\M}   { xfail *-*-* } } } */; ...
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
