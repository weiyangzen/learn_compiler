# Research: sources/ccache/src/third_party/blake3/blake3/blake3_sse41.c

## Purpose
This file implements the SSE4.1 C intrinsic backend for BLAKE3. It covers the same functional surface as the assembly backends in the listed sources, but does so in portable intrinsics code: single-block in-place compression, single-block XOF compression, a four-way parallel hash path, and the public `blake3_hash_many_sse41` entry point that mixes four-way SIMD processing with scalar leftovers.

## Important APIs and Data Structures
The public functions are `blake3_compress_in_place_sse41`, `blake3_compress_xof_sse41`, and `blake3_hash_many_sse41`. File-local helpers include low-level vector wrappers such as `loadu`, `storeu`, `addv`, `xorv`, `set1`, `set4`, and rotation helpers `rot16`, `rot12`, `rot8`, and `rot7`. Higher-level helpers are `g1`, `g2`, `diagonalize`, `undiagonalize`, `compress_pre`, `round_fn`, `transpose_vecs`, `transpose_msg_vecs`, `load_counters`, `blake3_hash4_sse41`, and `hash_one_sse41`.

The core data structure is `__m128i`, used both for the four-word rows of the BLAKE3 compression state and for lane-packed four-input hashing. `compress_pre` models the state as `rows[4]`, while `blake3_hash4_sse41` models it as `v[16]` plus sixteen transposed message vectors. Algorithm constants and schedules come from `blake3_impl.h`, including `IV`, `MSG_SCHEDULE`, `BLAKE3_BLOCK_LEN`, `BLAKE3_OUT_LEN`, and `BLAKE3_KEY_LEN`.

## Control Flow
The file contains two distinct compression formulations. `compress_pre` initializes the four-row state for a single block, loads four 128-bit message chunks, and executes seven rounds using `g1`/`g2` plus explicit message permutations. `blake3_compress_in_place_sse41` and `blake3_compress_xof_sse41` simply call `compress_pre` and then materialize either the new chaining value or the 64-byte XOF output by xor-combining the final rows.

The parallel hash path starts in `blake3_hash_many_sse41`. While at least four inputs remain, it calls `blake3_hash4_sse41`, which builds eight broadcast chaining-value vectors, derives lane-specific counters with `load_counters`, and loops over `blocks`. Each block iteration transposes four input blocks with `transpose_msg_vecs`, initializes sixteen working vectors, calls `round_fn` seven times, folds the result back into the hash vectors, and clears the start flag after the first block. At the end it transposes the final vectors back and stores four 32-byte outputs contiguously. Any remaining inputs are processed one at a time by `hash_one_sse41`, which repeatedly calls `blake3_compress_in_place_sse41`.

## Dependencies
This source depends directly on `blake3_impl.h` and `<immintrin.h>`. The former provides algorithm constants, type aliases, flag definitions, and scheduling tables; the latter provides SSE4.1 intrinsics such as `_mm_blend_epi16`, `_mm_shuffle_epi8`, `_mm_insert_epi32`-equivalent behavior through higher-level intrinsics, and prefetch support. The code assumes SSE4.1 availability because the rotation-by-byte helpers use `_mm_shuffle_epi8` and the round permutations use `_mm_blend_epi16`.

It also depends on standard library routines visible in the file body, specifically `memcpy` in `hash_one_sse41`. That dependency likely enters through the included implementation header or surrounding compilation environment.

## Integration Points
`blake3_hash_many_sse41` is the primary integration point for upper layers that want batched hashing over an array of input pointers. Its interface mirrors the assembly hash-many routines closely enough that a runtime dispatcher can likely swap between them based on CPU features and platform. The single-block functions integrate with code paths that need a direct compression primitive for chaining-value updates or XOF block generation.

Within the listed sources, this file also acts as a readable reference for the assembly variants. The same exported names and the same seven-round structure make it the clearest source for understanding the semantics of the lower-level assembly implementations. That reference role is an inference from comparative readability and symbol parity.

## Risks
The code is clearer than assembly but still delicate. The optimized row layout intentionally leaves `row1` unrotated, so every message shuffle in `compress_pre` is coupled to that layout decision; changing one without the other would silently break the permutation schedule. `round_fn` hardcodes the sequence of additions, xors, and rotations across sixteen vectors, making it sensitive to off-by-one schedule errors.

The batched path relies on correct transposition in both directions. `transpose_msg_vecs` and `transpose_vecs` must preserve lane ordering exactly, or outputs from different inputs would cross-contaminate. Counter handling also depends on the signed-compare carry trick in `load_counters`. Finally, the fallback mix of four-way and one-way processing means bugs can hide in edge cases where `num_inputs` is not a multiple of four.

## Test and Build Signals
The build signal is explicit SSE4.1 usage through `<immintrin.h>` intrinsics, especially `_mm_blend_epi16` and `_mm_shuffle_epi8`. `DEGREE` is fixed at 4, confirming the intended SIMD width for the batched path. The file exports exactly the same functional entry points as the assembly SSE4.1 source, which is a strong indicator that both are interchangeable backends selected by platform/toolchain policy.

There are no self-tests in the file. Useful correctness signals are the clear separation between single-block and hash-many APIs, reuse of `blake3_compress_in_place_sse41` in the scalar leftover path, and the seven explicit `round_fn` invocations that match BLAKE3’s round count. External unit tests or vector comparisons are not present here.
