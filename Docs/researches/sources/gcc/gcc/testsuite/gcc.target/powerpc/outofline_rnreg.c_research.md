# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/outofline_rnreg.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- Key callable units are the local test functions `calc` that express the code pattern GCC is expected to optimize or diagnose.

## Control flow
- Primary entry points: calc.
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile } */; /* { dg-require-effective-target ilp32 } */
- Compilation behavior depends on explicit options: /* { dg-options "-Os -frename-registers -fdump-rtl-rnreg" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.

## Test/build signals
- Build mode and target scope: /* { dg-do compile } */; /* { dg-require-effective-target ilp32 } */
- Key compiler flags: /* { dg-options "-Os -frename-registers -fdump-rtl-rnreg" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-rtl-dump-not "Register 11 in insn *" "rnreg" { target powerpc*-*-linux* } } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
