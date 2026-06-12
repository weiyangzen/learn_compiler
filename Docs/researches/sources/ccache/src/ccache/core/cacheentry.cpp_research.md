# Research: sources/ccache/src/ccache/core/cacheentry.cpp

## Purpose
`cacheentry.cpp` implements ccache’s on-disk cache entry container format. It parses and serializes entry headers, compresses or decompresses payloads, verifies XXH3-128 checksums, and enforces format-version, type, and size invariants for both manifest and result entries.

## Important APIs/data structures
- Static constants:
  - `k_static_header_fields_size`
  - `k_epilogue_fields_size`
  - `k_max_uncompressed_payload_size`
  - `CacheEntry::k_format_version = 1`
- `cache_entry_type_from_int(uint8_t)`: entry-type decoder.
- `CacheEntry::Header`
  - constructors from `Config`, raw bytes, or a file path
  - `inspect`, `parse`, `serialized_size`, `serialize`, `uncompressed_payload_size`
  - fields: magic, format version, entry type, compression type/level, `self_contained`, creation time, ccache version, namespace, entry size
- `CacheEntry`
  - constructor from raw bytes
  - `verify_checksum`
  - `header`, `payload`
  - `serialize` overloads and internal `do_serialize`

## Control flow
- Header creation from `Config` chooses compression type/level, sets `self_contained` based on result raw-file usage, stamps creation time/version/namespace, and logs compression choices.
- Header parsing uses `CacheEntryDataReader` to decode big-endian fields and validates magic and format version before reading strings and entry size.
- `CacheEntry` construction:
  - parses the header;
  - validates non-payload sizes and declared entry size;
  - rejects implausibly large uncompressed payloads;
  - slices payload and checksum regions;
  - optionally decompresses payload into `m_uncompressed_payload`.
- `verify_checksum` reserializes the header, hashes header plus stored payload bytes, and compares against the stored epilogue digest.
- Serialization paths normalize compression level if needed, reserve enough output space, serialize header, serialize or compress payload, compute checksum over header+payload, and append the digest epilogue.

## Dependencies
- Includes `cacheentry.hpp`, data-reader/writer helpers, exceptions, result serialization metadata, type helpers, file I/O, logging, time utilities, XXH3, and Zstandard helpers.
- Uses `CCACHE_VERSION` from `ccache.hpp`.

## Integration points
- `ccache.cpp` wraps manifest and result blobs in this format when storing to or retrieving from `storage::Storage`.
- `filerecompressor.cpp` reads headers from existing cache files and rewrites them at new compression levels.
- `CacheEntry::Header(const fs::path&)` supports lightweight header inspection without full cache-object materialization.

## Risks
- This file defines a wire format. Any incompatible change affects existing cache contents and remote/local interoperability.
- Header string lengths are stored in `uint8_t`, so version/namespace lengths are bounded and must remain small.
- Decompression safeguards are present, but malformed inputs still rely on downstream utility error handling remaining robust.
- `self_contained` semantics are subtle because they encode storage assumptions about raw files vs embedded payloads.

## Test/build signals
- The explicit format-version history in comments indicates backward-compatibility is important; tests should cover parsing legacy/current entries, checksum failures, compression round-trips, and malformed-size rejection.
- Build integration is central because many cache paths depend on this translation unit for serialization.
