# Research: sources/cmake/Utilities/cmcppdap/src/io.cpp

## Purpose
This file provides concrete `Reader`/`Writer`/`ReaderWriter` utilities for in-memory pipes, FILE-backed streams, composed read-write pairs, spying/tapping traffic, and formatted writes.

## Important APIs/Data Structures
- Anonymous helper classes:
  - `Pipe`: blocking in-memory duplex queue
  - `RW`: combines separate reader and writer into one `ReaderWriter`
  - `File`: wraps `FILE*` with synchronized reads/writes
  - `ReaderSpy` / `WriterSpy`: mirror traffic to another writer with a prefix
- Public factories:
  - `ReaderWriter::create(r, w)`
  - `pipe()`
  - `file(FILE*, bool)`
  - `file(const char* path)`
  - `spy(reader, sink, prefix)`
  - `spy(writer, sink, prefix)`
  - `writef(writer, fmt, ...)`

## Control Flow
1. `Pipe::read()` blocks on a condition variable until bytes arrive or the pipe closes.
2. `Pipe::write()` appends bytes and wakes blocked readers when transitioning from empty to non-empty.
3. `File` serializes reads and writes with separate mutexes and flushes on every write.
4. Spy wrappers delegate to the wrapped endpoint, then copy observed traffic to a side-channel sink.
5. `writef()` formats into a fixed buffer and writes the resulting bytes.

## Dependencies
- `dap/io.h`
- `<atomic>`, `<condition_variable>`, `<cstdarg>`, `<cstdio>`, `<cstring>`, `<deque>`, `<mutex>`, `<string>`

## Integration Points
- `content_stream` and network/session code consume these transport primitives.
- Tests can use `pipe()` and spy helpers to simulate connections and capture protocol traffic.

## Risks
- `file(const char* path)` opens with `"wb"`, so the returned object is write-only in practice even though the type is `ReaderWriter`.
- `writef()` truncates silently at 2048 bytes.
- `Pipe::read()` returns partial data on close, which is pragmatic but requires callers to handle EOF carefully.

## Test/Build Signals
- The listed subset has no dedicated `io.cpp` test, but `content_stream_test.cpp` and `network_test.cpp` exercise the surrounding stream interfaces indirectly.
