# Research: sources/ccache/src/ccache/core/filerecompressor.cpp

## Purpose
`filerecompressor.cpp` implements in-place recompression of existing cache entry files. It reads a cache file, verifies its integrity, rewrites it with a requested compression mode/level using atomic replacement, restores timestamps to preserve LRU behavior, and accumulates size statistics for the recompression run.

## Important APIs/data structures
- `DirEntry FileRecompressor::recompress(const DirEntry& dir_entry, std::optional<int8_t> level, KeepAtime keep_atime)`
- Metrics accessors: `content_size`, `old_size`, `new_size`
- Uses `core::CacheEntry::Header`, full `core::CacheEntry`, `AtomicFile`, `util::set_timestamps`, and `DirEntry`.
- Internal metric state is held in atomics: `m_content_size`, `m_old_size`, `m_new_size`.

## Control flow
- `recompress` starts with an optional `new_dir_entry` holder and installs a deferred timestamp-restore lambda.
- It reads only the header first via `CacheEntry::Header(dir_entry.path())`.
- Computes the desired compression level:
  - `level == nullopt` means recompress to uncompressed payload;
  - `level == 0` maps to `CacheEntry::default_compression_level`;
  - any other value is used directly.
- If the current header compression level differs from the desired level:
  - read the whole file;
  - parse full `CacheEntry` and verify checksum;
  - mutate header format/compression fields;
  - write a new serialized entry to an `AtomicFile`;
  - commit and refresh `new_dir_entry`.
- Regardless of whether rewriting happened, it accumulates content, old-size, and resulting-size metrics and returns the new or original `DirEntry`.

## Dependencies
- Includes `filerecompressor.hpp`, atomic file and cache entry primitives, exceptions, defer, expected, file I/O, and formatting helpers.

## Integration points
- Used by maintenance flows such as cache recompression or trim/recompress operations elsewhere in the project.
- Depends directly on `CacheEntry` wire-format stability and `AtomicFile` semantics.
- Timestamp restoration is explicitly designed to preserve cache cleanup/LRU expectations used by storage maintenance code.

## Risks
- Header-only inspection plus full-file rewrite assumes the file remains stable across the operation; concurrent mutation by another process could race.
- The “desired compression level” comparison is based on level and implied compression type semantics; future format changes could require richer comparison logic.
- Timestamp restoration is critical for cleanup correctness. Failing to restore them changes cache eviction behavior.

## Test/build signals
- Good regression tests include no-op recompression, compressed-to-uncompressed and compressed-level rewrite paths, checksum failure handling, and timestamp preservation.
- Atomic metrics make the class safe for concurrent aggregation, suggesting multithreaded maintenance usage may be expected.
