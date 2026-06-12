# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/mulic3-2.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- Key callable units are the local test functions `multiply` that express the code pattern GCC is expected to optimize or diagnose.

## Control flow
- Primary entry points: multiply.
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile } */; /* { dg-require-effective-target ppc_float128_sw } */; /* { dg-require-effective-target longdouble128 } */
- Compilation behavior depends on explicit options: /* { dg-options "-O2 -mabi=ibmlongdouble -Wno-psabi" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- The main risk is overfitting to a single expected lowering strategy when GCC could legally choose an equivalent implementation in future backend revisions.

## Test/build signals
- Build mode and target scope: /* { dg-do compile } */; /* { dg-require-effective-target ppc_float128_sw } */; /* { dg-require-effective-target longdouble128 } */
- Key compiler flags: /* { dg-options "-O2 -mabi=ibmlongdouble -Wno-psabi" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler {\mbl .*__multc3\M} } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
