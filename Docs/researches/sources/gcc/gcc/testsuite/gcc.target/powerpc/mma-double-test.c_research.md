# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/mma-double-test.c

## Purpose
- Runnable target test that validates PowerPC-specific code generation or builtin behavior by executing compiled code on matching hardware or an equivalent effective target.
- Covers MMA/Matrix Multiply Assist interfaces introduced for Power10, including accumulator objects, pair/quad assembly, and builtin lowering.

## Important APIs/data structures
- Builtin interfaces under test: __builtin_mma_assemble_pair, __builtin_mma_disassemble_acc, __builtin_mma_xvf64gerpp, __builtin_mma_xxsetaccz.
- Important data representations: __vector_pair, __vector_quad.
- Preprocessor scaffolding: SAVE_ACC.

## Control flow
- Primary entry points: MMA, init, init0, print, main.
- Contains 17 explicit loop(s), which is significant because the test often relies on vectorization, alignment, or induction-variable lowering decisions.
- Runtime validation follows the usual GCC testsuite pattern: compute results, compare against expected values, and abort immediately on the first mismatch.

## Dependencies
- Direct includes: `stdio.h`, `stdlib.h`, `altivec.h`
- Target gating and environment assumptions are encoded with DejaGnu directives such as: /* { dg-do run { target { power10_hw } } } */; /* { dg-do link { target { ! power10_hw } } } */; /* { dg-require-effective-target power10_ok } */; /* { dg-require-effective-target ppc_mma_hw } */
- Compilation behavior depends on explicit options: /* { dg-options "-mdejagnu-cpu=power10 -O2" } */

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.

## Risks
- The test is tightly coupled to ISA-level feature availability, so running it on a misconfigured CPU model or emulator can produce misleading failures.
- Runtime checks abort without recovery, which is good for testsuite clarity but gives limited diagnostic context unless DEBUG paths are enabled.

## Test/build signals
- Build mode and target scope: /* { dg-do run { target { power10_hw } } } */; /* { dg-do link { target { ! power10_hw } } } */; /* { dg-require-effective-target power10_ok } */; /* { dg-require-effective-target ppc_mma_hw } */
- Key compiler flags: /* { dg-options "-mdejagnu-cpu=power10 -O2" } */
- A passing run requires the executable to complete without calling `abort`/`__builtin_abort`; some files print more detail only when DEBUG is enabled.
