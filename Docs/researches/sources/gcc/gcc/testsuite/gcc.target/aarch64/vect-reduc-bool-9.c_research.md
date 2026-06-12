# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect-reduc-bool-9.c

## Purpose
- boolean reduction vectorization/runtime coverage. It is compile-only and mainly guards instruction selection or vectorizer decisions. The primary oracle is regex matching over emitted function bodies. Vectorizer dump patterns are part of the pass/fail criteria.

## Important APIs/Data Structures
- Functions or generated entry points under test: fand, fior, fxor.

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: fand, fior, fxor.
- The source contains 3 explicit loop(s), which are the vectorizer or runtime-check focal point.
- For compile-only cases, the effective control flow is secondary to the emitted body text matched by `check-function-bodies`.

## Dependencies
- DejaGnu harness directives constrain execution and options: dg-do compile; dg-options "-O3 -march=armv8-a -mautovec-preference=asimd-only -fno-schedule-insns -fno-reorder-blocks -fno-schedule-insns2 -fdump-tree-vect-details".

## Integration Points
- It exercises frontend-to-middle-end integration for `simd` attributes, vector clone generation, and backend ABI lowering.
- The test integrates with the vectorizer dump pipeline, not just the assembler printer, so both pass structure and final code matter.
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.
- Tree-dump expectations can become brittle when vectorizer diagnostics or loop-discovery wording changes.

## Test/Build Signals
- Harness mode/options: dg-do compile; dg-options "-O3 -march=armv8-a -mautovec-preference=asimd-only -fno-schedule-insns -fno-reorder-blocks -fno-schedule-insns2 -fdump-tree-vect-details".
- `check-function-bodies` validates whole emitted function bodies against embedded regex comments.
- Vectorizer dump signals: `optimized: loop vectorized` x3.
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.
