# Research: sources/ccache/src/ccache/core/result.cpp
## Purpose
Implements the result cache-entry format that stores compiler outputs, either embedded in the entry payload or as external raw files for clone/hard-link workflows.

## Important APIs/Data Structures
- `result::file_type_to_string`, `gcno_file_in_mangled_form`, `gcno_file_in_unmangled_form`.
- `result::Deserializer::visit` parses versioned result payloads and dispatches to a `Visitor`.
- `result::Serializer` accumulates file/data entries, computes serialized size, emits payload bytes, and records raw-file sidecars through `get_raw_files()`.

## Control Flow
- Deserialization reads a version header, validates the file count, then iterates markers that distinguish embedded data from raw-file references.
- Serialization accumulates entries via `add_data`/`add_file`, computes per-entry sizes, and writes either bytes inline or a raw-file marker plus metadata.
- `should_store_raw_file` restricts raw-file storage to object files even when clone/hard-link mode is enabled.

## Dependencies
- Depends on `Config`, `Context`, cache-entry readers/writers, filesystem helpers, `DirEntry`, path utilities, and statistics-related enums.
- Platform file access uses `open` and regular-file checks; object-file storage policy is influenced by `config.file_clone()` and `config.hard_link()`.

## Integration Points
- Writers feed this serializer when storing compile outputs; readers power `ResultRetriever`, `ResultExtractor`, and `ResultInspector`.
- Coverage file naming helpers are reused by retrieval logic that reconstructs `.gcno` outputs.

## Risks
- The raw-file policy deliberately excludes dependency and auxiliary outputs because compiler/linking behavior can corrupt or invalidate those files when hard-linked.
- Format versions and the `k_max_raw_file_entries` bound constrain backward compatibility and protect against malformed payloads.
- `serialize` populates `m_raw_files` as a side effect; reusing a serializer instance across multiple serializations would accumulate state unexpectedly.

## Test/Build Signals
- The file contains a precise binary-format comment block and throws hard errors for version and marker corruption.
- Comments cite prior issue-driven design decisions around `.d` files and hard-link safety, which are strong signals for regression tests around raw-file handling.
