# Research: sources/cmake/Utilities/cmlibrhash/librhash/sha3.c

## Purpose
`sha3.c` implements Keccak-based SHA-3 hashing for 224, 256, 384, and 512-bit outputs, plus an optional Keccak finalization mode when `USE_KECCAK` is enabled.

## Important APIs/Data Structures
- Exports `rhash_sha3_224_init()`, `rhash_sha3_256_init()`, `rhash_sha3_384_init()`, `rhash_sha3_512_init()`, `rhash_sha3_update()`, and `rhash_sha3_final()`.
- Uses `sha3_ctx`, which stores the full 25-lane permutation state, a rate-sized leftover buffer, `rest`, and `block_size`.
- Internal transforms include `keccak_theta()`, `keccak_pi()`, `keccak_chi()`, and `rhash_sha3_permutation()`.
- `keccak_round_constants` holds the 24 Iota constants.

## Control Flow
- `rhash_keccak_init()` clears the whole context and derives the rate-based `block_size` from the requested digest width.
- The four public init functions are thin wrappers selecting the corresponding capacity/rate pair.
- `rhash_sha3_update()` rejects post-finalization writes, tracks the residual byte count in `rest`, processes a partial buffered block when it fills, then consumes full blocks with an aligned fast path.
- `rhash_sha3_process_block()` XORs the incoming lanes into the sponge state up to the active rate and then runs the 24-round permutation.
- `rhash_sha3_final()` applies SHA-3 domain separation (`0x06`), sets the final `0x80` bit, permutes once more, marks the context finalized, and emits the digest in little-endian byte order.
- `rhash_keccak_final()` mirrors the same logic but uses Keccak's `0x01` suffix instead of SHA-3's `0x06`.

## Dependencies
- Uses `byte_order.h` for lane endianness conversions, rotation helpers, alignment checks, and final state serialization.
- Uses `assert.h` and `string.h`.
- Depends on `sha3.h` for the public context definition.

## Integration Points
- The registry behind `rhash.c` can bind multiple SHA-3 IDs to the same update/final code with different init functions.
- The `SHA3_FINALIZED` bit in `rest` is the contract that prevents accidental post-final mutation from the generic hashing layer.

## Risks
- SHA-3 padding rules are subtle; changing the domain suffix or final bit placement would silently break compatibility.
- `block_size` determines how many lanes are absorbed; any mismatch between init and final digest-length calculation would corrupt outputs.
- The implementation assumes callers will not treat `rest` as a raw byte count after finalization because its high bit becomes a state flag.

## Test/Build Signals
- Vector coverage should include all four SHA-3 widths and, when enabled, Keccak finalization behavior.
- Padding-edge tests around `block_size - 1` and exact block multiples are important because the suffix is written into the residual buffer.
- The aligned 64-bit input path should be covered on architectures with stricter alignment behavior.
