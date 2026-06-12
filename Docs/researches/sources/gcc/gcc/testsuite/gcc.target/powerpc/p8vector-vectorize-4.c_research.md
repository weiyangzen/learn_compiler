# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p8vector-vectorize-4.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.
- Exercises the tree vectorizer on PowerPC so the backend emits ISA-specific vector instructions and expected loop-shape decisions.

## Important APIs/data structures
- Builtin interfaces under test: __builtin_clz, __builtin_clzl, __builtin_clzll, __builtin_popcount, __builtin_popcountl, __builtin_popcountll.
- Preprocessor scaffolding: ALIGN, ALIGN_ATTR, DO_BUILTIN, DO_INT, SIZE.

## Control flow
- Contains 2 explicit loop(s), which is significant because the test often relies on vectorization, alignment, or induction-variable lowering decisions.
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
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
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-times "vclzw"     2 } } */; /* { dg-final { scan-assembler-times "vpopcntw"  2 } } */
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
