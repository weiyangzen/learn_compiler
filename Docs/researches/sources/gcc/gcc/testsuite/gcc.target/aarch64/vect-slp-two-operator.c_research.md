# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect-slp-two-operator.c

## Purpose
- SLP vectorization pattern coverage. It is compile-only and mainly guards instruction selection or vectorizer decisions. Vectorizer dump patterns are part of the pass/fail criteria.

## Important APIs/Data Structures
- Functions or generated entry points under test: x264_pixel_satd_8x4.
- Type aliases introduced locally: uint8_t=unsigned char, uint32_t=unsigned int.
- Local macros shape the test surface: HADAMARD4.

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: x264_pixel_satd_8x4.
- The source contains 1 explicit loop(s), which are the vectorizer or runtime-check focal point.

## Dependencies
- DejaGnu harness directives constrain execution and options: dg-do compile; dg-options "-O2 -ftree-vectorize -fdump-tree-vect -fdump-tree-vect-details".

## Integration Points
- The test integrates with the vectorizer dump pipeline, not just the assembler printer, so both pass structure and final code matter.

## Risks
- Tree-dump expectations can become brittle when vectorizer diagnostics or loop-discovery wording changes.

## Test/Build Signals
- Harness mode/options: dg-do compile; dg-options "-O2 -ftree-vectorize -fdump-tree-vect -fdump-tree-vect-details".
- Vectorizer dump signals: `vectorizing stmts using SLP`; `vectorized 1 loops` x1.
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.
