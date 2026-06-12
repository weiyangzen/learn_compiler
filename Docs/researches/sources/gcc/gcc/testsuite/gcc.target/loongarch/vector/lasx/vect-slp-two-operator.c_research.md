# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vect-slp-two-operator.c

## Purpose
This test checks that GCC's SLP vectorizer can combine a small Hadamard-like operator tree into vector statements on LoongArch with LASX enabled.

## Important APIs/Data Structures
- Macro `HADAMARD4` builds a four-output transform from four scalar inputs.
- Function `x264_pixel_satd_8x4` computes per-row packed differences and then applies the macro into a `uint32_t tmp[4][4]` buffer.
- `sink` is an external consumer preventing dead-code elimination.

## Control Flow
- Outer loop runs four times, advancing two pixel pointers by their strides.
- Inside the loop, it computes four packed `a0..a3` values and expands the Hadamard macro to produce four outputs.
- The test expects one loop to be vectorized and statements to be combined through SLP.

## Dependencies
- `-O2 -mlasx -ftree-vectorize -fdump-tree-vect -fdump-tree-vect-details`.
- No special headers.

## Integration Points
- Models a compact multimedia kernel similar to x264 SATD preprocessing.
- Exercises tree-vectorizer SLP diagnostics rather than final assembly.

## Risks
- Dump-string checks are sensitive to wording changes in GCC diagnostics.
- The test verifies vectorizer decisions, not final machine instruction quality.

## Test/Build Signals
- `scan-tree-dump "vectorizing stmts using SLP" "vect"`.
- `scan-tree-dump-times "vectorized 1 loops" 1 "vect"`.
- Compile-only.
