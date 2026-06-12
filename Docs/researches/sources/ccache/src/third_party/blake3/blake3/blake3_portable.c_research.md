# Research: sources/ccache/src/third_party/blake3/blake3/blake3_portable.c

## Purpose
`blake3_portable.c` is the scalar reference-style backend for BLAKE3. It implements the core compression function, XOF output generation, and batched hashing without SIMD intrinsics or assembly. It is both the universal fallback and the functional baseline that incomplete optimized backends reuse.

## Important APIs/data structures
- `rotr32`: 32-bit rotate-right helper.
- `g`: BLAKE3/BLAKE2-style mixing function operating on four state positions and two message words.
- `round_fn`: applies one round using `MSG_SCHEDULE[round]`.
- `compress_pre`: loads the block, initializes the 16-word working state, and runs all seven rounds.
- Exported portable entry points:
  - `blake3_compress_in_place_portable`
  - `blake3_compress_xof_portable`
  - `blake3_hash_many_portable`
- Internal helper:
  - `hash_one_portable`

## Control flow
- `compress_pre` is the center of the file:
  - Load all sixteen block words with `load32`.
  - Initialize `state[0..7]` from the chaining value, `state[8..11]` from `IV`, and `state[12..15]` from counter low/high, block length, and flags.
  - Execute seven rounds in order.
- `blake3_compress_in_place_portable` calls `compress_pre` and folds the upper and lower halves of the state into the chaining value with XOR.
- `blake3_compress_xof_portable` also calls `compress_pre`, but emits the full 64-byte output block: first half from `state[i] ^ state[i+8]`, second half from `state[i+8] ^ cv[i]`.
- `hash_one_portable` copies the key into a mutable chaining value, then processes each 64-byte block in sequence:
  - Add `flags_start` to the first block.
  - Add `flags_end` to the last block.
  - Compress in place and advance the input pointer.
  - Serialize the final chaining value to a 32-byte output.
- `blake3_hash_many_portable` iterates over `inputs[]`, calling `hash_one_portable` per input and incrementing the counter only when requested.

## Dependencies
- `blake3_impl.h` for constants, `MSG_SCHEDULE`, `IV`, endian helpers, and output serializers.
- `string.h` for `memcpy`.
- No architecture-specific headers or intrinsics.

## Integration points
- `blake3_dispatch.c` uses this file as the final fallback for all operations and as the scalar implementation on unsupported targets.
- `blake3_neon.c` explicitly calls `blake3_compress_in_place_portable` for its single-input fallback path.
- The exported portable functions satisfy the backend declarations in `blake3_impl.h`, making them link-compatible with the dispatch layer.

## Risks
- This file is performance-critical even as a fallback because some optimized backends depend on it for missing primitives or leftovers.
- The code assumes fixed full-block processing in `hash_one_portable`; partial-block handling must therefore occur in higher-level code before calling into this backend.
- `compress_pre` manually unrolls block word loads and rounds. That helps predictability but increases maintenance cost if the algorithm contract changes.

## Test/build signals
- The lack of architecture-specific dependencies makes this the most portable implementation and the likely baseline for correctness comparisons.
- Because NEON leftovers call back into this file, it implicitly serves as an oracle for at least part of optimized backend validation.
- The file is small and deterministic, which makes it a natural target for unit tests or cross-backend output comparisons even though those tests are not present here.
