# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p9-minmax-1.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- Key callable units are the local test functions `dbl_max1`, `dbl_max2`, `dbl_min1`, `dbl_min2`, `dbl_cmp_eq`, `dbl_cmp_ne`, `dbl_cmp_gt`, `dbl_cmp_ge` that express the code pattern GCC is expected to optimize or diagnose.

## Control flow
- Primary entry points: dbl_max1, dbl_max2, dbl_min1, dbl_min2, dbl_cmp_eq, dbl_cmp_ne, dbl_cmp_gt, dbl_cmp_ge, dbl_cmp_lt, dbl_cmp_le....
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile } */; /* { dg-require-effective-target powerpc_vsx } */
- Compilation behavior depends on explicit options: /* { dg-options "-mdejagnu-cpu=power9 -mvsx -O2 -mpower9-minmax -ffast-math" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do compile } */; /* { dg-require-effective-target powerpc_vsx } */
- Key compiler flags: /* { dg-options "-mdejagnu-cpu=power9 -mvsx -O2 -mpower9-minmax -ffast-math" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-not "fsel"      } } */; /* { dg-final { scan-assembler     "xscmpeqdp" } } */; /* { dg-final { scan-assembler     "xscmpgtdp" } } */; /* { dg-final { scan-assembler     "xscmpgedp" } } */; /* { dg-final { scan-assembler-not "xscmpodp"  } } */; ...
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
