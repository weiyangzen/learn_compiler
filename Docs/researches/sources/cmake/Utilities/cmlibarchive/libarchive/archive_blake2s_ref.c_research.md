# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_blake2s_ref.c

## Purpose
`archive_blake2s_ref.c` is the reference C implementation of the BLAKE2s hash. It provides parameterized initialization, keyed hashing, block compression, streaming updates, finalization, and a one-shot convenience API.

## Important APIs/Data Structures
- Static constants: `blake2s_IV[8]` and `blake2s_sigma[10][16]`.
- Internal helpers:
  `blake2s_set_lastnode()`, `blake2s_is_lastblock()`, `blake2s_set_lastblock()`,
  `blake2s_increment_counter()`, `blake2s_init0()`, `blake2s_compress()`.
- Public APIs:
  `blake2s_init_param()`, `blake2s_init()`, `blake2s_init_key()`,
  `blake2s_update()`, `blake2s_final()`, `blake2s()`.
- Compression macros: `G` and `ROUND` encode the BLAKE2s round function.

## Control Flow
- `blake2s_init()` and `blake2s_init_key()` build a `blake2s_param` block and delegate to `blake2s_init_param()`, which XORs the parameter block into the IV-derived initial state.
- Keyed initialization feeds a zero-padded key block through `blake2s_update()` and then wipes the stack buffer.
- `blake2s_update()` accumulates bytes in `S->buf`, compresses full blocks, increments the byte counter, and leaves a partial tail buffered.
- `blake2s_final()` validates output sizing and one-shot finalization rules, marks the last block, pads the final buffer, compresses once more, serializes the chaining state, and wipes the temporary output buffer.
- `blake2s()` is a convenience wrapper that validates parameters and chains init -> update -> final.

## Dependencies
- Includes `archive_platform.h`, `archive_blake2.h`, and `archive_blake2_impl.h`.
- Uses helper primitives for endian loads/stores, rotations, and secure zeroization.
- Standard dependencies are minimal: `stdint.h`, `string.h`, `stdio.h`.

## Integration Points
- This file implements the `blake2s_*` declarations from `archive_blake2.h`.
- `archive_blake2sp_ref.c` depends on these functions for its leaf and root hashing steps.
- The code is self-contained, so libarchive can ship BLAKE2s without requiring OpenSSL, mbedTLS, or another external provider.

## Risks
- Hash correctness depends on exact counter handling, last-block flags, and endian serialization; small mistakes change every output.
- `blake2s_final()` rejects repeated finalization, so callers must treat contexts as consumed after final.
- The reference implementation favors portability over maximum speed.

## Test/Build Signals
- `SUPERCOP` support exposes a `crypto_hash()` adapter for benchmark/test harnesses.
- `BLAKE2S_SELFTEST` builds a standalone `main()` that checks known-answer vectors from `blake2-kat.h`.
- Key material and temporary output buffers are explicitly wiped, which is a security-oriented implementation signal.
