# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p8vector-builtin-2.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- Builtin interfaces under test: __builtin_altivec_vaddudm, __builtin_altivec_vmaxsd, __builtin_altivec_vminsd, __builtin_altivec_vrld, __builtin_altivec_vsld, __builtin_altivec_vsrad, __builtin_altivec_vsubudm.
- AltiVec/VSX APIs used directly: vec_abs, vec_add, vec_cmpeq, vec_cmplt, vec_cmpne, vec_max, vec_min, vec_rl, vec_sl, vec_sra, vec_sub, vec_vaddudm, and 7 more AltiVec helpers.
- Important data representations: vector bool char, vector bool int, vector bool long long, vector bool short, vector float, vector long long, vector signed char, vector signed int, vector unsigned char, vector unsigned int, and 1 more vector/scalar types.

## Control flow
- Primary entry points: sign_add_1, sign_add_2, sign_add_3, sign_sub_1, sign_sub_2, sign_sub_3, sign_min_1, sign_min_2, sign_min_3, sign_max_1....
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Direct includes: `altivec.h`
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile { target { powerpc*-*-* } } } */; /* { dg-skip-if "" { powerpc*-*-darwin* } } */; /* { dg-require-effective-target powerpc_vsx } */
- Compilation behavior depends on explicit options: /* { dg-options "-mdejagnu-cpu=power8 -mvsx -O2 -ftree-vectorize -fvect-cost-model=dynamic -fno-unroll-loops -fno-unroll-all-loops" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do compile { target { powerpc*-*-* } } } */; /* { dg-skip-if "" { powerpc*-*-darwin* } } */; /* { dg-require-effective-target powerpc_vsx } */
- Key compiler flags: /* { dg-options "-mdejagnu-cpu=power8 -mvsx -O2 -ftree-vectorize -fvect-cost-model=dynamic -fno-unroll-loops -fno-unroll-all-loops" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-times "vaddudm" 	5 } } */; /* { dg-final { scan-assembler-times "vsubudm" 	6 } } */; /* { dg-final { scan-assembler-times "vmaxsd"  	4 } } */; /* { dg-final { scan-assembler-times "vminsd"  	3 } } */; /* { dg-final { scan-assembler-times "vmaxud"  	2 } } */; ...
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
