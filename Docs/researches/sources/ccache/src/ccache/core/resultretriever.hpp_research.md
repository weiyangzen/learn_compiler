# Research: sources/ccache/src/ccache/core/resultretriever.hpp
## Purpose
Declares the visitor that turns cached result entries back into concrete build outputs in the caller’s working tree.

## Important APIs/Data Structures
- `ResultRetriever(const Context&, std::optional<Hash::Digest> result_key = std::nullopt)`
- Callback overrides `on_embedded_file` and `on_raw_file`.
- Private helpers `get_dest_path` and `write_dependency_file`; nested `WriteError` specializes user-visible write failures.

## Control Flow
- The class is designed to be driven by `result::Deserializer`, with the optional result key enabling raw-file recovery from local storage.

## Dependencies
- Depends on result metadata, `Context`, filesystem paths, optional values, and `Hash::Digest`.

## Integration Points
- Sits between cache-hit lookup and the caller-visible filesystem side effects of a hit.

## Risks
- The optional `result_key` means callers must know whether the result came from local storage before asking the retriever to handle raw entries.

## Test/Build Signals
- Narrow declaration; most behavioral coverage belongs in end-to-end result retrieval tests rather than unit-level interface tests.
