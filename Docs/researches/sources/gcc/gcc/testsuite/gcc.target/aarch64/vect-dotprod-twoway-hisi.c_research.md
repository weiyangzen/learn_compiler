# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect-dotprod-twoway-hisi.c

## Purpose
- dot-product vectorization/codegen coverage. It is an execute-time test that checks observable results rather than assembler alone. The test also inspects final assembly for specific AArch64 mnemonics. Vectorizer dump patterns are part of the pass/fail criteria.

## Important APIs/Data Structures
- Assembler patterns/oracles: \[ \t\]udot\tz\[0-9\]+.s, z\[0-9\]+.h, z\[0-9\]+.h; \[ \t\]sdot\tz\[0-9\]+.s, z\[0-9\]+.h, z\[0-9\]+.h.

## Control Flow
- The source contains 2 explicit loop(s), which are the vectorizer or runtime-check focal point.
- Conditional checks appear 2 time(s), typically for early-break logic, lane validation, or abort-on-mismatch behavior.
- Failure paths terminate immediately through `abort`/`__builtin_abort`, which keeps the runtime oracle simple.

## Dependencies
- Direct includes: stdint.h, stdlib.h.
- DejaGnu harness directives constrain execution and options: dg-do run; dg-require-effective-target vect_dotprod_hisi; dg-options "-static -O3 -ftree-vectorize -fdump-tree-vect-details -save-temps".
- Target feature gating is explicit via `#pragma GCC target`: +sme2.

## Integration Points
- The test integrates with the vectorizer dump pipeline, not just the assembler printer, so both pass structure and final code matter.
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.
- Runtime integration includes libgcc/libc support for the generated binary and stable execution semantics on AArch64 hardware or simulator.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.
- Tree-dump expectations can become brittle when vectorizer diagnostics or loop-discovery wording changes.
- Execute tests can miss latent codegen issues if the chosen input values do not cover corner cases such as signed overflow boundaries or NaN behavior.

## Test/Build Signals
- Harness mode/options: dg-do run; dg-require-effective-target vect_dotprod_hisi; dg-options "-static -O3 -ftree-vectorize -fdump-tree-vect-details -save-temps".
- Assembler/body expectations: `\[ \t\]udot\tz\[0-9\]+.s, z\[0-9\]+.h, z\[0-9\]+.h`; `\[ \t\]sdot\tz\[0-9\]+.s, z\[0-9\]+.h, z\[0-9\]+.h`.
- Vectorizer dump signals: `vectorized 1 loops` x2; `vect_recog_dot_prod_pattern: detected` x46.
- A successful run means both compilation and runtime value checks passed without triggering `abort`.
