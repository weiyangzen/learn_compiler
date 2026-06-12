# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/mma-builtin-error.c

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.
- Covers MMA/Matrix Multiply Assist interfaces introduced for Power10, including accumulator objects, pair/quad assembly, and builtin lowering.

## Important APIs/data structures
- Builtin interfaces under test: __builtin_mma_pmxvi8ger4.
- Important data representations: __vector_quad.

## Control flow
- Success criteria are expressed through DejaGnu final checks that scan emitted assembler, dump files, or diagnostics after compilation/linking.

## Dependencies
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do compile } */; /* { dg-require-effective-target power10_ok } */
- Compilation behavior depends on explicit options: /* { dg-options "-O2 -mdejagnu-cpu=power10" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Its observable contract is not a library ABI but the generated compiler artifact: assembler mnemonics, dump annotations, or expected error text consumed by the testsuite harness.

## Risks
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.
- Diagnostic tests depend on exact frontend validation wording or argument-range checks, so message churn in GCC may require test updates.

## Test/build signals
- Build mode and target scope: /* { dg-do compile } */; /* { dg-require-effective-target power10_ok } */
- Key compiler flags: /* { dg-options "-O2 -mdejagnu-cpu=power10" } */
- Pass/fail signals come from final harness checks: foo (__vector_quad *dst, vec_t vec0, vec_t vec1) /* { dg-error "argument 5 must be a literal between 0 and 15, inclusive" } */
- A passing compile expects the frontend to reject the marked construct with the annotated diagnostic.
