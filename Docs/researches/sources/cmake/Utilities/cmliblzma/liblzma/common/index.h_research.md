# Research: sources/cmake/Utilities/cmliblzma/liblzma/common/index.h

## Purpose
Defines small shared constants and inline helpers for `.xz` Index sizing that are needed by both liblzma internals and tests without pulling in the full internal header stack.

## Important APIs/Data Structures
- Constants: `UNPADDED_SIZE_MIN`, `UNPADDED_SIZE_MAX`, `INDEX_INDICATOR`.
- Declarations: `lzma_index_padding_size()`, `lzma_index_prealloc()`.
- Inline helpers: `vli_ceil4()`, `index_size_unpadded()`, `index_size()`, `index_stream_size()`.

## Control Flow
There is no stateful control flow, only arithmetic helpers. The functions encode `.xz` structural rules: Index records are VLI-based, the Index field is padded to four bytes, and total Stream size includes header, blocks, padded Index, and footer.

## Dependencies
Intentionally does not include `common.h` or `lzma.h`; it assumes callers include the required type definitions first.

## Integration Points
Used throughout index encode/decode, hash validation, and tests that need the same size formulas without dragging in the full private API.

## Risks
These arithmetic helpers are foundational. Any mistake here would propagate into footer backward-size validation, file-size computations, and Index padding checks across multiple source files.

## Test/Build Signals
The header comment explicitly documents include-order constraints as part of its design. Because the helpers are inline, logic changes affect many compilation units immediately.
