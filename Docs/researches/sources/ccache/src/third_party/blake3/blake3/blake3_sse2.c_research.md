# Research: sources/ccache/src/third_party/blake3/blake3/blake3_sse2.c

## Purpose
`blake3_sse2.c` is the x86 SSE2 backend implemented in C intrinsics. It accelerates both single-block compression and four-way batched hashing using 128-bit SIMD registers. Functionally it is the SSE2 counterpart to the portable backend, but structurally it splits into a single-input compression path and a 4-lane `hash_many` path.

## Important APIs/data structures
- SSE helpers around `__m128i`:
  - `loadu`, `storeu`
  - `addv`, `xorv`
  - `set1`, `set4`
  - `rot16`, `rot12`, `rot8`, `rot7`
- Single-block primitives:
  - `g1`, `g2`
  - `diagonalize`, `undiagonalize`
  - `blend_epi16`
  - `compress_pre`
  - `blake3_compress_in_place_sse2`
  - `blake3_compress_xof_sse2`
- Four-way hashing primitives:
  - `round_fn`
  - `transpose_vecs`
  - `transpose_msg_vecs`
  - `load_counters`
  - `blake3_hash4_sse2`
  - `hash_one_sse2`
  - `blake3_hash_many_sse2`
- `DEGREE` is fixed at `4`.

## Control flow
- `compress_pre` implements the 7-round compression function with hand-written message permutations:
  - Load the chaining value into `rows[0..1]`, IV into `rows[2]`, and counter/block metadata into `rows[3]`.
  - Load the message block as four vectors.
  - Round 1 explicitly reshapes message words from input order into the groups needed by the column/row mixing scheme.
  - Rounds 2-7 apply a fixed permutation derived from the previous round’s message layout.
- `blake3_compress_in_place_sse2` and `blake3_compress_xof_sse2` call `compress_pre` and then emit either a folded chaining value or the full 64-byte XOF block.
- The batched path works differently:
  - `transpose_msg_vecs` loads one 16-byte slice from each of four inputs, prefetches future data, and transposes lanes so each vector contains the same word position across four inputs.
  - `load_counters` computes four counters in parallel, including carry into the high 32 bits when incrementing.
  - `blake3_hash4_sse2` loops over blocks, builds vector state `v[16]`, runs seven `round_fn` rounds, folds into `h_vecs`, and transposes the final state back into four 32-byte outputs.
  - `blake3_hash_many_sse2` processes groups of four inputs, then handles leftovers one input at a time with `hash_one_sse2`.

## Dependencies
- `blake3_impl.h` for shared constants, schedules, key sizes, and prototypes.
- `<immintrin.h>` for SSE2 intrinsics.
- `memcpy` for key/output copying in the single-input fallback path.

## Integration points
- `blake3_dispatch.c` selects this backend when SSE2 is available and stronger x86 backends are not chosen.
- The exported symbols match the prototypes in `blake3_impl.h`; they can be supplied either by this C file or by the Unix assembly implementation with the same names.
- The hash-many ABI matches portable, NEON, and higher x86 backends, which keeps the dispatch layer simple.

## Risks
- This file duplicates a large amount of algorithm structure from other backends, especially round logic and message permutations. Any algorithmic fix must be replicated carefully.
- `blend_epi16` emulates blending without requiring SSE4.1, but that extra logic is easy to get wrong and is deeply tied to the message schedule encoding.
- There is potential maintenance overlap with `blake3_sse2_x86-64_unix.S`, which exports the same public symbols for some Unix x86-64 builds.
- Prefetching and manual permutation tuning are performance-sensitive and may vary across x86 microarchitectures.

## Test/build signals
- The file is written in portable intrinsics rather than assembly, which makes it a plausible fallback when assembler support is unavailable even on x86.
- Comments point to specific upstream optimization discussions, indicating this implementation follows performance-tuned SSE2 design rather than a naive intrinsic translation.
- The presence of both vectorized and scalar-tail logic suggests expected testing across batch sizes greater than and less than `DEGREE`.
