# Research: sources/ccache/src/ccache/core/manifest.cpp
## Purpose
Implements the manifest cache-entry format used by direct mode to map a source-key lookup to a result digest based on included-file paths, hashes, sizes, and timestamps.

## Important APIs/Data Structures
- `Manifest::read`, `look_up_result_digest`, `add_result`, `serialized_size`, `serialize`, and `inspect`.
- Internal structures are `FileInfo` (path index, digest, size, mtime, ctime) and `ResultEntry` (referenced file-info indexes plus result key).
- The file defines the serialized wire format and a `std::hash<Manifest::FileInfo>` specialization backed by `XXH3_64`.

## Control Flow
- `read` deserializes a versioned payload, validates indexes, and either replaces the current manifest or merges incoming entries through `add_result`.
- `look_up_result_digest` scans results newest-first and calls `result_matches`, which first checks stat data, then optionally hashes included files only when necessary.
- `add_result` enforces size caps, deduplicates path/file-info rows, and appends only new `ResultEntry` combinations.

## Dependencies
- Uses cache entry data readers/writers, `Context`, `hash_source_code_file`, sloppiness/config flags, and utility time/logging/string helpers.
- File matching depends on compiler type and argument analysis through `ctx.config` and `ctx.args_info`.

## Integration Points
- Direct-mode lookup uses `look_up_result_digest` to decide whether a manifest still points at a valid cached result.
- Result storage updates manifests through `add_result`, so this file sits between include-file hashing and result retrieval.

## Risks
- Manifest growth is capped by hard resets (`clear()`) once entry limits are exceeded; that avoids pathological cost but sacrifices history abruptly.
- `file_stat_matches` sloppiness can skip content hashing and rely on timestamps, which improves speed but intentionally weakens correctness guarantees.
- Precompiled-header handling is compiler-sensitive: Clang/other PCH builds reject changed mtimes even if file size or content shortcuts might otherwise match.

## Test/Build Signals
- The implementation documents its binary format explicitly and throws on version/index corruption.
- Static assertions on `FileInfo` layout and version comments indicate serialized-compatibility maintenance is important.
- Comments reference pathological scenarios and prior correctness tradeoffs, which are likely covered by targeted manifest/direct-mode tests.
