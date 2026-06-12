# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/mma-builtin-1.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.
- Covers MMA/Matrix Multiply Assist interfaces introduced for Power10, including accumulator objects, pair/quad assembly, and builtin lowering.

## Important APIs/data structures
- Builtin interfaces under test: __builtin_mma_pmxvbf16ger2, __builtin_mma_pmxvbf16ger2nn, __builtin_mma_pmxvbf16ger2np, __builtin_mma_pmxvbf16ger2pn, __builtin_mma_pmxvbf16ger2pp, __builtin_mma_pmxvf16ger2, __builtin_mma_pmxvf16ger2nn, __builtin_mma_pmxvf16ger2np, __builtin_mma_pmxvf16ger2pn, __builtin_mma_pmxvf16ger2pp, __builtin_mma_pmxvf32ger, __builtin_mma_pmxvf32gernn, and 36 more builtins.
- Important data representations: __vector_quad.

## Control flow
- Primary entry points: foo0, foo1, foo2, foo3, foo4, foo4b, foo5, foo5b, foo6, foo6b....
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile } */; /* { dg-require-effective-target power10_ok } */
- Compilation behavior depends on explicit options: /* { dg-options "-Wno-psabi -mdejagnu-cpu=power10 -O2" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- Assembler or dump-pattern assertions are brittle against backend refactors, instruction aliases, or harmless scheduling/code-shape changes.
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.

## Test/build signals
- Build mode and target scope: /* { dg-do compile } */; /* { dg-require-effective-target power10_ok } */
- Key compiler flags: /* { dg-options "-Wno-psabi -mdejagnu-cpu=power10 -O2" } */
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-times {\mlxv\M} 40 } } */; /* { dg-final { scan-assembler-times {\mlxvp\M} 12 } } */; /* { dg-final { scan-assembler-times {\mstxvp\M} 40 } } */; /* { dg-final { scan-assembler-times {\mxxmfacc\M} 20 } } */; /* { dg-final { scan-assembler-times {\mxxmtacc\M} 6 } } */; ...
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
