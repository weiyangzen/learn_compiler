# Research: sources/cmake/Utilities/cmcppdap/src/content_stream.h

## Purpose
This header declares the byte-stream framing helpers used to read and write DAP `Content-Length` messages over generic transports.

## Important APIs/Data Structures
- `class ContentReader`
  - constructors, move assignment, `isOpen()`, `close()`, `read()`
  - private buffered parsing helpers and `std::deque<uint8_t> buf`
- `class ContentWriter`
  - constructors, move assignment, `isOpen()`, `close()`, `write()`
- Uses `OnInvalidData` from `session.h`.

## Control Flow
The header itself is declarative. It exposes a pull-based reader that returns one framed payload string per call and a push-based writer that wraps strings with the DAP header.

## Dependencies
- STL: `deque`, `memory`, `string`
- C header: `stdint.h`
- Local: `dap/session.h`

## Integration Points
- Depends on forward-declared `Reader` and `Writer` stream abstractions.
- The implementation in [content_stream.cpp](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/content_stream.cpp) is the concrete bridge between raw I/O and session-level message parsing.

## Risks
- Including `session.h` for `OnInvalidData` couples a low-level framing helper to higher-level session policy.
- Move-only usage patterns are implied by move assignment but copy semantics are absent, so consumers must manage ownership carefully.

## Test/Build Signals
- Public API behavior is validated in [content_stream_test.cpp](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/content_stream_test.cpp).
