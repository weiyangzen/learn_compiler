# Research: sources/ccache/src/third_party/blake3/blake3/blake3_avx512.c

## Purpose
This file implements the AVX-512 BLAKE3 backend in C intrinsics. It covers both single-compression helpers and bulk parallel hashing/XOF generation, scaling across 4-, 8-, and 16-way vectorized execution before falling back to a single-input helper. It is the high-level SIMD counterpart to the hand-written AVX2 assembly backends.

## Important APIs/Data Structures
- Public functions:
  - `blake3_compress_xof_avx512`
  - `blake3_compress_in_place_avx512`
  - `blake3_hash_many_avx512`
  - `blake3_xof_many_avx512`
- Internal vector helpers:
  - Load/store/add/xor/set/rotate wrappers for `__m128i`, `__m256i`, and `__m512i`.
  - Round functions `round_fn4`, `round_fn8`, `round_fn16`.
  - Message transposition helpers `transpose_msg_vecs4/8/16` and lower-level transpose routines for 128/256/512-bit vectors.
  - Counter loaders `load_counters4/8/16`.
  - Width-specific workers `blake3_hash4_avx512`, `blake3_hash8_avx512`, `blake3_hash16_avx512`, `blake3_xof4_avx512`, `blake3_xof8_avx512`, `blake3_xof16_avx512`, and `hash_one_avx512`.
- Important external data/contracts from `blake3_impl.h`:
  - `IV`, `MSG_SCHEDULE`, `BLAKE3_BLOCK_LEN`, `BLAKE3_OUT_LEN`, `BLAKE3_KEY_LEN`.
  - Helpers such as `counter_low`, `counter_high`, and `load_block_words`.

## Control Flow
- `compress_pre` builds the 4-row BLAKE3 compression state and executes 7 rounds for a single block using 128-bit vectors. The first round uses explicit input-order shuffles; later rounds use the fixed message permutation derived from prior round state.
- `blake3_compress_xof_avx512` and `blake3_compress_in_place_avx512` reuse `compress_pre` and differ only in how they finalize/store output words.
- The width-specific hash/XOF workers follow a common pattern:
  - Broadcast key or chaining value words across lanes.
  - Materialize per-lane counters, block lengths, and flags.
  - Load messages from independent inputs, transpose them into lane-major vectors, and prefetch future blocks.
  - Run 7 BLAKE3 rounds using `round_fn4`, `round_fn8`, or `round_fn16`.
  - Fold the state with xor and transpose output vectors back into per-input byte layout.
- `blake3_hash_many_avx512` is a lane-width dispatcher:
  - Process 16 inputs at a time when possible.
  - Then 8-input batches.
  - Then 4-input batches.
  - Then scalar fallback via `hash_one_avx512`.
  - Counter advancement depends on `increment_counter`.
- `blake3_xof_many_avx512` uses the same descending-width dispatch strategy for output blocks.

## Dependencies
- Includes `blake3_impl.h` and `<immintrin.h>`.
- Requires AVX-512 intrinsics, plus some AVX2/128-bit intrinsics used in narrower helpers and transposition code.
- Depends on compiler support for AVX-512 rotate/shuffle intrinsics and on the surrounding BLAKE3 integration for runtime CPU dispatch.
- The code assumes BLAKE3’s 7-round schedule and fixed 64-byte block size.

## Integration Points
- Acts as the AVX-512 backend behind higher-level BLAKE3 dispatch in the vendored ccache copy.
- Shares function signatures and output layout with the portable backend and AVX2 assembly backends, allowing runtime selection without changing callers.
- `hash_many` and `xof_many` are the main bridge points used by tree hashing and XOF generation code higher in the BLAKE3 stack.

## Risks
- Intrinsics-heavy transpose logic is the main maintenance hazard: the code relies on exact lane ordering across 128-, 256-, and 512-bit paths.
- The 4-, 8-, and 16-lane workers are structurally similar but independently implemented, so a fix in one width may not propagate to the others.
- `load_counters16` contains explicit carry logic with a comment about a historical GCC intrinsic issue; this is a correctness-sensitive, compiler-sensitive area.
- AVX-512 availability is platform-dependent, so this file may compile successfully yet receive limited runtime coverage unless dispatch tests force the path.

## Test/Build Signals
- Build signals:
  - Inclusion of `<immintrin.h>` and extensive `_mm512_*` usage means compilation requires AVX-512-capable compiler flags/toolchain support.
  - Comments around GCC 5.4 intrinsic behavior show that compiler-version quirks have affected this file before.
- Test signals:
  - Parity tests should compare this backend with portable BLAKE3 across compress, hash-many, and XOF-many APIs.
  - Coverage should include 1/4/8/16 input counts, non-incrementing vs incrementing counters, final-block flags, and multi-block chains.
  - Width-transition cases are particularly valuable because the public dispatchers stitch together 16-, 8-, 4-, and scalar workers in one call.
