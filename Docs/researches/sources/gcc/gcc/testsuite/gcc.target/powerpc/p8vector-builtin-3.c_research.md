# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p8vector-builtin-3.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- Builtin interfaces under test: __builtin_altivec_vpkudum, __builtin_altivec_vpkuhum, __builtin_altivec_vpkuwum, __builtin_altivec_vupkhsw, __builtin_vec_vupkhsw.
- AltiVec/VSX APIs used directly: vec_pack, vec_unpackh, vec_unpackl, vec_vpkudum, vec_vpkuhum, vec_vpkuwum, vec_vupklsw.
- Important data representations: vector bool char, vector bool int, vector bool long long, vector bool short, vector int, vector long long, vector short, vector signed char, vector unsigned char, vector unsigned int, and 2 more vector/scalar types.

## Control flow
- Primary entry points: vi_pack_1, vi_pack_2, vi_pack_3, vi_pack_4, vs_pack_1, vs_pack_2, vs_pack_3, vc_pack_1, vc_pack_2, vc_pack_3....
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Direct includes: `altivec.h`
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile { target { powerpc*-*-* } } } */; /* { dg-skip-if "" { powerpc*-*-darwin* } } */; /* { dg-require-effective-target powerpc_vsx } */
- Compilation behavior depends on explicit options: /* { dg-options "-mdejagnu-cpu=power8 -mvsx -O3 -ftree-vectorize -fvect-cost-model=dynamic" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do compile { target { powerpc*-*-* } } } */; /* { dg-skip-if "" { powerpc*-*-darwin* } } */; /* { dg-require-effective-target powerpc_vsx } */
- Key compiler flags: /* { dg-options "-mdejagnu-cpu=power8 -mvsx -O3 -ftree-vectorize -fvect-cost-model=dynamic" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-times "vpkudum" 4 } } */; /* { dg-final { scan-assembler-times "vpkuwum" 3 } } */; /* { dg-final { scan-assembler-times "vpkuhum" 3 } } */; /* { dg-final { scan-assembler-times "vupklsw" 3 } } */; /* { dg-final { scan-assembler-times "vupkhsw" 3 } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
