# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p9-xxbr-1.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.

## Important APIs/data structures
- AltiVec/VSX APIs used directly: vec_revb.
- Important data representations: vector bool char, vector bool int, vector bool short, vector char, vector double, vector float, vector int, vector short, vector signed char, vector unsigned char, and 2 more vector/scalar types.

## Control flow
- Primary entry points: rev_char, rev_bool_char, rev_schar, rev_uchar, rev_short, rev_bool_short, rev_ushort, rev_int, rev_bool_int, rev_uint....
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Direct includes: `altivec.h`
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile } */; /* { dg-require-effective-target powerpc_vsx } */
- Compilation behavior depends on explicit options: /* { dg-options "-mdejagnu-cpu=power9 -mvsx -O3" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do compile } */; /* { dg-require-effective-target powerpc_vsx } */
- Key compiler flags: /* { dg-options "-mdejagnu-cpu=power9 -mvsx -O3" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-times "xxbrd" 1 } } */; /* { dg-final { scan-assembler-times "xxbrh" 3 } } */; /* { dg-final { scan-assembler-times "xxbrw" 4 } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
