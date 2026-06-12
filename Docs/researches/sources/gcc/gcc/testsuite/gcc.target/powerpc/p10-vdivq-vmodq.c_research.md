# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p10-vdivq-vmodq.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- Key callable units are the local test functions `u_div`, `u_mod`, `s_div`, `s_mod` that express the code pattern GCC is expected to optimize or diagnose.

## Control flow
- Primary entry points: u_div, u_mod, s_div, s_mod.
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-require-effective-target int128 } */; /* { dg-require-effective-target power10_ok } */
- Compilation behavior depends on explicit options: /* { dg-options "-mdejagnu-cpu=power10 -O2" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-require-effective-target int128 } */; /* { dg-require-effective-target power10_ok } */
- Key compiler flags: /* { dg-options "-mdejagnu-cpu=power10 -O2" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler {\mvdivsq\M} } } */; /* { dg-final { scan-assembler {\mvdivuq\M} } } */; /* { dg-final { scan-assembler {\mvmodsq\M} { xfail *-*-* } } } */; /* { dg-final { scan-assembler {\mvmoduq\M} { xfail *-*-* } } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
