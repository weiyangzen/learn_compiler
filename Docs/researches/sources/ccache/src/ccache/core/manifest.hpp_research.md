# Research: sources/ccache/src/ccache/core/manifest.hpp
## Purpose
Declares the `core::Manifest` serializer/deserializer that records included-file metadata and result-key associations for direct-mode cache hits.

## Important APIs/Data Structures
- Public API: `read`, `look_up_result_digest`, `add_result`, `serialized_size`, `serialize`, and `inspect`.
- `FileStats` and `FileStater` abstract size/mtime/ctime lookup for included files.
- Private storage is split into `m_files`, `m_file_infos`, and `m_results` to deduplicate path strings and file metadata.

## Control Flow
- Consumers read an existing manifest, query it for a matching result digest, then append new result information after successful compiles.
- The design implies a normalize-then-index approach rather than storing full per-result file records inline.

## Dependencies
- Inherits `core::Serializer`, uses `Hash::Digest`, `util::TimePoint`, spans, optional values, and a forward-declared `Context`.

## Integration Points
- Used by cache storage code and CLI inspection tooling.
- The `FileStater` callback allows callers to provide synthetic or cached file-stat data while keeping manifest logic centralized.

## Risks
- Because matching uses both stat information and digests, callers must provide consistent path and stat semantics or manifest reuse will drift.

## Test/Build Signals
- Versioned static constant `k_format_version` and the serializer base class show that binary compatibility is part of the contract.
