# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p8vector-builtin-8.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- AltiVec/VSX APIs used directly: vec_addc, vec_adde, vec_addec, vec_adds, vec_bperm, vec_eqv, vec_gb, vec_nand, vec_orc, vec_perm, vec_pmsum_be, vec_shasigma_be, and 6 more AltiVec helpers.
- Important data representations: vector          double, vector bool     char, vector bool     int, vector bool     long long, vector bool     short, vector bool char, vector bool int, vector bool long long, vector bool short, vector double, and 8 more vector/scalar types.

## Control flow
- Primary entry points: foo.
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Direct includes: `altivec.h`
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile } */; /* { dg-require-effective-target powerpc_vsx } */; /* { dg-require-effective-target int128 } */
- Compilation behavior depends on explicit options: /* { dg-options "-mvsx -O2" } */; /* { dg-additional-options "-mdejagnu-cpu=power8" { target { ! has_arch_pwr8 } } } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do compile } */; /* { dg-require-effective-target powerpc_vsx } */; /* { dg-require-effective-target int128 } */
- Key compiler flags: /* { dg-options "-mvsx -O2" } */; /* { dg-additional-options "-mdejagnu-cpu=power8" { target { ! has_arch_pwr8 } } } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-times "vaddcuq" 2 } } */; /* { dg-final { scan-assembler-times "vaddeuqm" 2 } } */; /* { dg-final { scan-assembler-times "vaddecuq" 2 } } */; /* { dg-final { scan-assembler-times "vaddcuw" 6 } } */; /* { dg-final { scan-assembler-times "vadduwm" 4 } } */; ...
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
