# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p9-vec-length-full-5.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.
- Exercises the tree vectorizer on PowerPC so the backend emits ISA-specific vector instructions and expected loop-shape decisions.

## Important APIs/data structures
- The file mainly contributes declarative directives and lightweight scaffolding rather than a large API surface.

## Control flow
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Direct includes: `p9-vec-length-5.h`
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile } */; /* { dg-require-effective-target lp64 } */; /* { dg-require-effective-target powerpc_vsx } */
- Compilation behavior depends on explicit options: /* { dg-options "-mdejagnu-cpu=power9 -mvsx -O2 -ftree-vectorize -fno-vect-cost-model -fno-unroll-loops -fno-trapping-math" } */; /* { dg-additional-options "--param=vect-partial-vector-usage=2" } */; /* { dg-additional-options "-mno-strict-align" { target opt_mstrict_align } } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do compile } */; /* { dg-require-effective-target lp64 } */; /* { dg-require-effective-target powerpc_vsx } */
- Key compiler flags: /* { dg-options "-mdejagnu-cpu=power9 -mvsx -O2 -ftree-vectorize -fno-vect-cost-model -fno-unroll-loops -fno-trapping-math" } */; /* { dg-additional-options "--param=vect-partial-vector-usage=2" } */; /* { dg-additional-options "-mno-strict-align" { target opt_mstrict_align } } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-not   {\mstxv\M} } } */; /* { dg-final { scan-assembler-not   {\mlxvx\M} } } */; /* { dg-final { scan-assembler-not   {\mstxvx\M} } } */; /* { dg-final { scan-assembler-times {\mlxvl\M} 21 } } */; /* { dg-final { scan-assembler-times {\mstxvl\M} 21 } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
