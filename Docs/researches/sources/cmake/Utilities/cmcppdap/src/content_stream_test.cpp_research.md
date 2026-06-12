# Research: sources/cmake/Utilities/cmcppdap/src/content_stream_test.cpp

## Purpose
This file validates DAP message framing and parsing behavior for `ContentReader` and `ContentWriter`, including robustness against partial reads and malformed non-DAP traffic.

## Important APIs/Data Structures
- Local `SingleByteReader` wrapper forces one-byte reads to stress incremental parsing.
- Tests:
  - `Write`
  - `Read`
  - `ShortRead`
  - `PartialReadAndParse`
  - `HttpRequest`

## Control Flow
1. `Write` asserts exact header/body concatenation for multiple messages.
2. `Read` and `ShortRead` verify payload extraction even when garbage exists between framed messages.
3. `PartialReadAndParse` confirms buffered incremental assembly works across multiple small writes.
4. `HttpRequest` feeds an HTTP POST containing a `Content-Length` header and asserts strict mode closes the stream instead of treating it as DAP traffic.

## Dependencies
- `content_stream.h`
- `string_buffer.h`
- GoogleTest/GoogleMock
- `<memory>`

## Integration Points
- Confirms the framing layer used before JSON/session dispatch can safely parse stream transports.
- The HTTP test documents an intended security boundary when `kClose` is selected.

## Risks
- The tests do not explore oversized lengths, zero-length payload semantics beyond returning empty string, or malformed CRLF sequences beyond the HTTP case.

## Test/Build Signals
- Strong direct regression coverage for all public behaviors in `ContentReader` and `ContentWriter`.
