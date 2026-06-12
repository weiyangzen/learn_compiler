# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/mma-builtin-2.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.
- Covers MMA/Matrix Multiply Assist interfaces introduced for Power10, including accumulator objects, pair/quad assembly, and builtin lowering.

## Important APIs/data structures
- Builtin interfaces under test: __builtin_mma_pmxvf64ger, __builtin_mma_pmxvf64gernn, __builtin_mma_pmxvf64gernp, __builtin_mma_pmxvf64gerpn, __builtin_mma_pmxvf64gerpp, __builtin_mma_xvf64ger, __builtin_mma_xvf64gernn, __builtin_mma_xvf64gernp, __builtin_mma_xvf64gerpn, __builtin_mma_xvf64gerpp.
- Important data representations: __vector_pair, __vector_quad.

## Control flow
- Primary entry points: foo0, foo1, foo2, foo3.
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
- Pass/fail signals come from final harness checks: /* { dg-final { scan-assembler-times {\mxxmfacc\M} 4 } } */; /* { dg-final { scan-assembler-times {\mxxmtacc\M} 2 } } */; /* { dg-final { scan-assembler-times {\mlxv\M} 4 } } */; /* { dg-final { scan-assembler-times {\mlxvp\M} 8 } } */; /* { dg-final { scan-assembler-times {\mstxvp\M} 8 } } */; ...
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
