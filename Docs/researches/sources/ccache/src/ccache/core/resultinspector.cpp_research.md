# Research: sources/ccache/src/ccache/core/resultinspector.cpp
## Purpose
Implements a lightweight visitor that prints a human-readable summary of a result cache entry.

## Important APIs/Data Structures
- `ResultInspector::on_header` prints format version and file count.
- `on_embedded_file` and `on_raw_file` print file number, logical file type, and byte count.

## Control Flow
- The implementation is purely event-driven: `result::Deserializer` drives callbacks, and the inspector emits formatted lines to its `FILE*`.

## Dependencies
- Depends on result metadata and formatting helpers; `Context` is included but not materially used in the logic shown.

## Integration Points
- Used by the `--inspect` CLI flow when the inspected cache entry is a result rather than a manifest.

## Risks
- This is intentionally shallow inspection: it reports metadata only, not content or semantic validation beyond what deserialization already enforces.

## Test/Build Signals
- Simple formatting logic means regression risk is mostly around keeping file-type strings synchronized with `result.cpp`.
