# Research: sources/cmake/Utilities/cmcppdap/src/content_stream.cpp

## Purpose
This file implements DAP message framing on top of arbitrary byte streams. `ContentReader` parses `Content-Length` headers and payload bodies; `ContentWriter` emits the same wire format.

## Important APIs/Data Structures
- `ContentReader`
  - constructor takes a `Reader` plus `OnInvalidData`
  - `read()`, `isOpen()`, `close()`
  - private parsing helpers `scan`, `match`, `matchAny`, `buffer`, `badHeader`
- `ContentWriter`
  - `write(const std::string&)`
  - `isOpen()`, `close()`
- Internal buffer is `std::deque<uint8_t>`.

## Control Flow
1. `ContentReader::read()` either scans for or strictly matches `Content-Length:` depending on `OnInvalidData`.
2. It skips spaces/tabs, parses decimal length, requires `\r\n\r\n`, then buffers exactly that many payload bytes.
3. Invalid headers return `""`; with `kClose`, invalid input also closes the reader.
4. `ContentWriter::write()` prepends `Content-Length: <n>\r\n\r\n` and writes header then body.

## Dependencies
- `content_stream.h`
- `dap/io.h`
- `string.h`, `algorithm`

## Integration Points
- Intended to sit between raw `Reader`/`Writer` transports and higher-level JSON/session logic.
- [content_stream_test.cpp](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/content_stream_test.cpp) exercises framing and bad-header handling.

## Risks
- `read()` returns an empty string both for EOF and malformed input, so callers need `isOpen()` or policy context to distinguish cases.
- In ignore mode, `scan()` can skip arbitrary garbage until a matching header appears, which is useful for robustness but increases ambiguity around mixed-protocol streams.
- `buffer()` assumes `reader` is non-null once used; default-constructed `ContentReader` is only safe if not read from.

## Test/Build Signals
- [content_stream_test.cpp](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/content_stream_test.cpp) covers normal framing, single-byte reads, partial feeds, garbage skipping, and malicious HTTP request rejection under `kClose`.
