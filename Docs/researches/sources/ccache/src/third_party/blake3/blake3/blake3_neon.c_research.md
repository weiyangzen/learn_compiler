# Research: sources/ccache/src/third_party/blake3/blake3/blake3_neon.c

## Purpose
`blake3_neon.c` provides the ARM NEON backend for batched BLAKE3 hashing. Its optimized path processes four independent inputs in parallel using 128-bit NEON vectors, while its single-input fallback still reuses the portable compression routine. This makes it a partial NEON implementation focused on `hash_many`, not a full NEON replacement for every primitive.

## Important APIs/data structures
- Vector helpers on `uint32x4_t`:
  - `loadu_128`, `storeu_128`
  - `add_128`, `xor_128`
  - `set1_128`, `set4`
  - `rot16_128`, `rot12_128`, `rot8_128`, `rot7_128`
- `round_fn4(uint32x4_t v[16], uint32x4_t m[16], size_t r)`: vectorized BLAKE3 round over four lanes.
- `transpose_vecs_128` and `transpose_msg_vecs4`: reorganize four independent message streams into lane-major vectors.
- `load_counters4`: materializes low/high counter vectors, optionally incremented across four lanes.
- `blake3_hash4_neon`: main 4-way parallel hashing kernel.
- `hash_one_neon`: scalar fallback wrapper for leftover inputs.
- `blake3_hash_many_neon`: exported backend used by dispatch.

## Control flow
- The file first enforces little-endian ARM with a preprocessor error on `__ARM_BIG_ENDIAN`.
- Helper routines then wrap unaligned loads/stores and BLAKE3’s rotate/add/xor primitives using NEON intrinsics.
- `blake3_hash4_neon` implements the main vectorized flow:
  - Broadcast the key words into eight state vectors.
  - Compute low/high counter vectors using `load_counters4`.
  - For each block:
    - Set `flags_end` on the last block.
    - Transpose four input blocks into sixteen message vectors.
    - Initialize `v[16]` from chaining values, IV, counters, block length, and flags.
    - Run seven rounds via `round_fn4`.
    - Fold the result back into `h_vecs`.
  - Transpose the final hash vectors back to output-major order and store four 32-byte outputs.
- `blake3_hash_many_neon` repeatedly feeds groups of four inputs into `blake3_hash4_neon`. Remaining inputs are handled one by one via `hash_one_neon`.
- `hash_one_neon` is not fully NEONized. It loops over blocks and calls `blake3_compress_in_place_portable`, then copies the 32-byte chaining value to output.

## Dependencies
- `blake3_impl.h` for message schedule, constants, flags, counter helpers, and key sizes.
- `<arm_neon.h>` for NEON intrinsics.
- `memcpy` from the standard library.
- The portable compression symbol is forward-declared and used directly for leftovers.

## Integration points
- `blake3_dispatch.c` calls `blake3_hash_many_neon` when `BLAKE3_USE_NEON == 1` and no x86 backend applies.
- This backend shares the same `hash_many` ABI as portable and x86 implementations, so higher layers remain oblivious to the architecture.
- It depends on shared constants from `blake3_impl.h`, especially `MSG_SCHEDULE`, `IV`, `BLAKE3_BLOCK_LEN`, `BLAKE3_OUT_LEN`, and `BLAKE3_KEY_LEN`.
- The explicit use of `blake3_compress_in_place_portable` means the NEON and scalar backends are coupled at link time.

## Risks
- The file contains explicit TODOs for `compress_neon` and `hash2_neon`, so the implementation is intentionally incomplete.
- Leftover single-input handling is scalar, which limits speedups for small batches or tail cases.
- The code relies on compiler-specific vector shuffle builtins in `rot8_128` for Clang and sufficiently new GCC, with a slower fallback otherwise.
- Big-endian ARM is unsupported and intentionally fails the build.
- Because this file only exports `blake3_hash_many_neon`, single-block compression dispatch on ARM still routes through portable code elsewhere.

## Test/build signals
- The `#error` on big-endian ARM is a strong build signal that this backend is only validated on little-endian targets.
- The comments around rotate implementations cite microarchitecture testing and known upstream performance work, suggesting this code was tuned empirically.
- TODO comments explicitly mark missing optimized primitives, which is a maintenance and benchmarking signal.
- The exported surface is small, so a build that enables `BLAKE3_USE_NEON` only needs this file to satisfy `hash_many`; it does not claim full primitive coverage.
