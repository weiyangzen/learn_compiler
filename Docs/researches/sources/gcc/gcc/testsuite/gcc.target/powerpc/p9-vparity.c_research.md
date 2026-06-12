# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p9-vparity.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- AltiVec/VSX APIs used directly: vec_vprtyb, vec_vprtybd, vec_vprtybq, vec_vprtybw.
- Important data representations: vector int, vector long long, vector unsigned int, vector unsigned long long.

## Control flow
- Primary entry points: parity_v4si_1s, parity_v4si_2s, parity_v4si_1u, parity_v4si_2u, parity_v2di_1s, parity_v2di_2s, parity_v2di_1u, parity_v2di_2u, parity_v1ti_1s, parity_v1ti_2s....
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Direct includes: `altivec.h`
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile { target lp64 } } */; /* { dg-skip-if "" { powerpc*-*-darwin* } } */; /* { dg-require-effective-target int128 } */; /* { dg-require-effective-target powerpc_vsx } */
- Compilation behavior depends on explicit options: /* { dg-options "-mdejagnu-cpu=power9 -mvsx -O2" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do compile { target lp64 } } */; /* { dg-skip-if "" { powerpc*-*-darwin* } } */; /* { dg-require-effective-target int128 } */; /* { dg-require-effective-target powerpc_vsx } */
- Key compiler flags: /* { dg-options "-mdejagnu-cpu=power9 -mvsx -O2" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler "vprtybd" } } */; /* { dg-final { scan-assembler "vprtybq" } } */; /* { dg-final { scan-assembler "vprtybw" } } */; /* { dg-final { scan-assembler-not "vpopcntb" } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
