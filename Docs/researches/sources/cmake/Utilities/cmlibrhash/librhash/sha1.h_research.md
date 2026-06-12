# Research: sources/cmake/Utilities/cmlibrhash/librhash/sha1.h

## Purpose
`sha1.h` declares the SHA-1-specific context layout and the three streaming entry points used by LibRHash.

## Important APIs/Data Structures
- Defines `sha1_block_size` as `64` and `sha1_hash_size` as `20`.
- Declares `sha1_ctx` with `message[64]`, `length`, and `hash[5]`.
- Declares `rhash_sha1_init()`, `rhash_sha1_update()`, and `rhash_sha1_final()`.

## Control Flow
- The header describes a classic streaming hash contract: initialize once, call update any number of times, finalize once to materialize the digest.
- The context shape makes leftover buffering explicit: partial bytes live in `message[]` until a full block is available.

## Dependencies
- Includes `ustd.h` for `uint64_t` and `size_t`.
- The implementation side depends on byte-order utilities, but the header itself keeps the external contract minimal.

## Integration Points
- This header is consumed by the algorithm registry and by `sha1.c`.
- Digest size and context layout must stay aligned with metadata used by generic LibRHash extraction and formatting routines.

## Risks
- The context fields are public at the C level, so any external code reaching into them becomes coupled to this exact layout.
- The header does not expose algorithm-specific validation helpers; callers are expected to rely on the generic `rhash` API.

## Test/Build Signals
- The constants are simple, but they form ABI-relevant expectations for any code that embeds or serializes `sha1_ctx`.
- Build portability depends on `ustd.h` providing consistent fixed-width integer types.
