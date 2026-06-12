# Research: sources/ccache/src/ccache/hash.cpp
## Purpose
Implements the core BLAKE3-based hashing primitive used throughout ccache for source, binary, and metadata digests.

## Important APIs/Data Structures
- `Hash::enable_debug`, `digest`, `hash_delimiter`, `hash(std::span<const uint8_t>)`, `hash(int64_t)`, `hash_fd`, and `hash_file`.
- Internal helpers `hash_buffer` and `add_debug_text`.
- Uses a fixed delimiter marker `HASH_DELIMITER` to separate logical hash sections safely.

## Control Flow
- Construction initializes a `blake3_hasher`.
- Hashing methods feed raw bytes or encoded integers into the hasher and optionally mirror them into debug binary/text streams.
- File hashing opens the path and delegates to `hash_fd`, which streams bytes through `util::read_fd`.

## Dependencies
- Depends on BLAKE3, file-descriptor/file helpers, path conversion, logging, and Win32 compatibility wrappers.

## Integration Points
- Used by manifest matching, source hashing, binary hashing, inode-cache keys, and command-output hashing.
- Hash-debug streams support diagnosing cache-key composition.

## Risks
- Debug output mirrors hashed content verbatim, which is useful for diagnostics but could expose large or sensitive inputs if enabled broadly.
- Integer hashing uses raw binary representation of `int64_t`, so the contract is internal and assumes consistent endianness expectations wherever those hashes are compared.

## Test/Build Signals
- Streaming file/fd hashing and delimiter behavior are critical invariants for cache-key stability.
- BLAKE3 finalization is intentionally reusable after additional updates, which should be preserved by any refactor.
