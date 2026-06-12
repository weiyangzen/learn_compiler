# Research: sources/cmake/Utilities/cmlibrhash/librhash/sha1.c

## Purpose
`sha1.c` implements the SHA-1 compression function and the standard init/update/final streaming interface used by LibRHash.

## Important APIs/Data Structures
- Exports `rhash_sha1_init()`, `rhash_sha1_update()`, and `rhash_sha1_final()`.
- Uses `sha1_ctx`, which holds a 64-byte message buffer, total processed length, and five-word internal state.
- Internal helpers include round constants `K0..K3`, logical macros `CHO`, `PAR`, `MAJ`, and the block compressor `rhash_sha1_process_block()`.

## Control Flow
- `rhash_sha1_init()` zeroes length and seeds the five initial SHA-1 state words.
- `rhash_sha1_update()` appends data into the leftover buffer, compresses a partial block when filled, then processes as many aligned 64-byte blocks as possible before caching the tail.
- `rhash_sha1_process_block()` expands the message schedule to 80 words and performs the four SHA-1 round families in unrolled form.
- `rhash_sha1_final()` appends `0x80`, zero padding, and the 64-bit bit length, runs the final block(s), and writes the digest in big-endian order.

## Dependencies
- Uses `byte_order.h` for endian conversion, word rotation, alignment checks, and output copy helpers.
- Includes `string.h` for block copies.
- Depends on `sha1.h` for the context definition and exported prototypes.

## Integration Points
- This implementation is registered as the SHA-1 backend through the algorithm table consumed by `rhash.c`.
- The final digest layout matches LibRHash's generic digest extraction logic, which may byte-swap depending on metadata flags.

## Risks
- SHA-1 is cryptographically weak for collision resistance; this matters if higher layers treat it as a security primitive rather than a compatibility checksum.
- The code assumes the algorithm registry supplies the correct digest offset and size for generic extraction in `rhash.c`.
- Unrolled round logic is fast but harder to audit than a looped reference implementation.

## Test/Build Signals
- Alignment-sensitive fast paths (`IS_ALIGNED_32`) should be exercised with both aligned and unaligned inputs.
- Padding and message-length logic deserve tests around sizes `55`, `56`, `63`, `64`, and multi-block boundaries.
- Endianness helpers are central; cross-platform digest-vector tests are the main signal for correctness.
