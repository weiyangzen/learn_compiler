# Research: sources/ccache/src/ccache/core/resultextractor.hpp
## Purpose
Declares a `result::Deserializer::Visitor` implementation that extracts cached result files to a chosen directory.

## Important APIs/Data Structures
- `using GetRawFilePathFunction = std::function<std::filesystem::path(uint8_t)>;`
- Constructor accepts an output directory plus an optional raw-file resolver.
- Overrides `on_embedded_file` and `on_raw_file`.

## Control Flow
- Visitors receive each result entry in sequence from `result::Deserializer`; embedded and raw entries are handled through separate callbacks.

## Dependencies
- Depends on `result.hpp`, filesystem paths, spans, optional callbacks, and standard string/function types.

## Integration Points
- Used by CLI result extraction and any future tooling that wants a filesystem dump instead of compile-context restoration.

## Risks
- Raw-file extraction depends on caller-supplied path resolution; the class itself cannot infer raw storage layout.

## Test/Build Signals
- The design as a thin visitor wrapper suggests tests should mostly exercise it through real `result::Deserializer` payloads.
