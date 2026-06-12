# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect-widen-sub.c

## Purpose
- widening arithmetic vectorization/runtime coverage. It is an execute-time test that checks observable results rather than assembler alone. The test also inspects final assembly for specific AArch64 mnemonics. Vectorizer dump patterns are part of the pass/fail criteria.

## Important APIs/Data Structures
- Functions or generated entry points under test: usub_opt, usub_nonopt, ssub_opt, ssub_nonopt, init.
- Local macros shape the test surface: ARR_SIZE.

## Control Flow
- Execution starts in `main`, which prepares test data, invokes the helper kernels, and validates the result.
- The source contains 5 explicit loop(s), which are the vectorizer or runtime-check focal point.
- Conditional checks appear 2 time(s), typically for early-break logic, lane validation, or abort-on-mismatch behavior.

## Dependencies
- Direct includes: stdint.h, string.h.
- DejaGnu harness directives constrain execution and options: dg-do run; dg-options "-O3 -save-temps -fdump-tree-vect-details".
- Target feature gating is explicit via `#pragma GCC target`: +nosve.

## Integration Points
- The test integrates with the vectorizer dump pipeline, not just the assembler printer, so both pass structure and final code matter.
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.
- Runtime integration includes libgcc/libc support for the generated binary and stable execution semantics on AArch64 hardware or simulator.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.
- Tree-dump expectations can become brittle when vectorizer diagnostics or loop-discovery wording changes.
- Execute tests can miss latent codegen issues if the chosen input values do not cover corner cases such as signed overflow boundaries or NaN behavior.
- Feature gating assumes a non-SVE code path; target-default changes could invalidate the intended backend path.

## Test/Build Signals
- Harness mode/options: dg-do run; dg-options "-O3 -save-temps -fdump-tree-vect-details".
- Vectorizer dump signals: `add new stmt.*VEC_WIDEN_MINUS_LO`; `add new stmt.*VEC_WIDEN_MINUS_HI`.
- A successful run means both compilation and runtime value checks passed without triggering `abort`.
