# Research: sources/cmake/Source/cmUVStreambuf.h

## Purpose
Implements a `std::basic_streambuf` over a libuv stream so asynchronous libuv reads can be consumed through synchronous iostream extraction.

## Important APIs/Data Structures
Defines the templated `cmBasicUVStreambuf`, aliased as `cmUVStreambuf`. Key state includes the attached `uv_stream_t*`, saved previous `stream->data`, configurable putback size, input buffer storage, and an EOF flag.

## Control Flow
`open()` attaches the stream buffer to a libuv stream and swaps itself into `stream->data`; `close()` stops reading and restores prior stream data. `underflow()` drives the event loop with `uv_run(UV_RUN_ONCE)` until new bytes arrive or EOF is reached. `StreamReadStartStop`, `HandleAlloc`, and `StreamRead` cooperate to manage libuv read callbacks and preserve a putback region in the buffer.

## Dependencies
Uses libuv, standard stream-buffer utilities, memory movement helpers, and `cmUVHandlePtr.h` for shared libuv conventions.

## Integration Points
This class allows libuv-managed process output to be consumed through conventional C++ input-stream APIs, which simplifies callers that prefer blocking extraction over callback-style reads.

## Risks
The class commandeers `stream->data`, so it must coordinate with any other consumer of that field. `underflow()` actively runs the event loop, which can re-enter unrelated libuv work on the same loop and surprise callers expecting isolated IO behavior.

## Test/Build Signals
Critical behavior includes preserving the putback area, restoring prior `stream->data` on close, and correctly treating negative `nread` as EOF. Since the implementation is header-only, compiler and platform coverage is the main build signal.
