# Research: sources/cmake/Utilities/cmliblzma/liblzma/lz/lz_encoder_hash.h

## Purpose
Provides the hash-size constants and hashing macros used by the LZ match finders to map 2-, 3-, and 4-byte prefixes into hash-table positions.

## Important APIs/Data Structures
- Hash-size/mask constants such as `HASH_2_SIZE`, `HASH_3_SIZE`, `HASH_4_SIZE`, and the fixed offsets `FIX_3_HASH_SIZE`, `FIX_4_HASH_SIZE`, `FIX_5_HASH_SIZE`.
- Prefix-hash macros like `hash_2_calc`, `hash_3_calc`, `hash_4_calc`, and match-table variants `mt_hash_*`.
- Optional `lzma_lz_hash_table[256]` declaration for big-endian deterministic hashing.

## Control Flow
There is no standalone function flow; behavior is encoded in macros that expect local variables such as `cur` and `mf`. The macros compute one or more hash values and offsets used immediately by match-finder search or skip routines.

## Dependencies
Depends on endianness macros, optional `lz_encoder_hash_table.h`, or the shared CRC32 table from `check.h` on the common path. It also relies on helpers like `read16ne`.

## Integration Points
Included by `lz_encoder.c` and `lz_encoder_mf.c`. These macros are the low-level hashing primitive behind every compiled match-finder implementation.

## Risks
Because this is macro-heavy code, correctness depends on the surrounding scope providing the expected identifiers and types. The big-endian special case exists specifically to preserve byte-for-byte identical encoder output across architectures.

## Test/Build Signals
Cross-endian determinism is the most important signal. Coverage should include both little-endian CRC-table hashing and big-endian table-based hashing configurations.
