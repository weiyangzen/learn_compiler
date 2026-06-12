# Research: sources/ccache/src/ccache/core/result.hpp
## Purpose
Defines the result-entry serialization contract, file-type taxonomy, and visitor interfaces used to store and restore cached compiler outputs.

## Important APIs/Data Structures
- `enum class FileType` enumerates all stored output kinds, including objects, dependency files, diagnostics, split DWARF, coverage notes, stdout/stderr, and MSVC source dependencies.
- `Deserializer` owns a byte span and exposes `visit(Visitor&)`; `Visitor` has `on_header`, `on_embedded_file`, and `on_raw_file`.
- `Serializer` derives from `core::Serializer`, tracks `FileEntry` variants, and exposes `add_data`, `add_file`, `serialized_size`, `serialize`, `use_raw_files`, and `get_raw_files`.

## Control Flow
- Callers construct a serializer, register outputs, write bytes into a cache entry, then later construct a deserializer to replay the stored files through a visitor implementation.

## Dependencies
- Depends on the generic serializer interface, byte spans, `Config`, `Context`, filesystem paths, and `std::variant`.

## Integration Points
- This header is the shared contract between cache writers and all result consumers (`ResultRetriever`, `ResultExtractor`, `ResultInspector`).
- Coverage-file path helpers tie result file types back to compile-context naming conventions.

## Risks
- `FileType` numeric values are serialized and therefore stable ABI; reordering or removing entries would require a format bump.
- `Serializer::add_data` stores spans, so callers must keep backing storage alive until `serialize()` runs.

## Test/Build Signals
- Extensive comments label serialized invariants and output semantics, suggesting compatibility-sensitive tests across result versions and file-type combinations.
