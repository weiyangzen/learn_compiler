# Research: sources/cmake/Source/cmUVStream.h

## Purpose
Provides higher-level C++ stream-style and callback-style read adapters for libuv `uv_stream_t` handles.

## Important APIs/Data Structures
Defines `cmBasicUVIStream`, aliased as `cmUVIStream`, which wraps `cmBasicUVStreambuf`, and `cmUVStreamReadHandle`, which stores a reusable read buffer plus `OnRead` and `OnFinish` callbacks. The free template `cmUVStreamRead(...)` starts asynchronous reading and returns ownership of the callback state.

## Control Flow
The `cmBasicUVIStream` methods simply forward open/close state to the underlying stream buffer. `cmUVStreamRead` binds a newly allocated handle into `stream->data`, starts `uv_read_start`, resizes the buffer during allocation callbacks, forwards completed chunks to `OnRead`, and on EOF/error invokes `OnFinish` and stops reading.

## Dependencies
Depends on libuv, `cmUVHandlePtr.h`, `cmUVStreambuf.h`, and standard function/memory/istream utilities.

## Integration Points
This header bridges CMake's libuv subprocess and event-loop code with both standard iostream consumers and callback-based asynchronous readers. It is a natural companion to `cmUVProcessChain` output and error streams.

## Risks
`cmUVStreamRead` overwrites `stream->data`, so callers must ensure no competing owner depends on that field. The callback handle must stay alive for as long as reading continues, since the stream callbacks cast `stream->data` back to `cmUVStreamReadHandle`.

## Test/Build Signals
Behavioral signals include chunk delivery, EOF handling, and compatibility between the callback reader and `uv_stream_t::data` usage conventions. Being header-only, compile coverage across different call patterns matters.
