# Research: sources/cmake/Utilities/cmcppdap/src/string_buffer.h

## Purpose
This header implements a simple in-memory `Reader`/`Writer` used to accumulate written chunks and read them back in order. It is a lightweight utility transport for tests or local buffering.

## Important APIs/Data Structures
The main type is `dap::StringBuffer`, which implements both `Reader` and `Writer`. State is held in a backing `std::string`, a `std::deque<size_t>` of `chunk_lengths`, and a `closed` flag. Public helpers are `create()`, `write(const std::string&)`, and `string()`.

## Control Flow
`write()` appends raw bytes to the backing string and records the chunk size in `chunk_lengths`. `read()` consumes from the front of the string, bounded by the requested byte count and the current chunk size, then either shrinks the current chunk length or pops it when exhausted. `close()` flips the closed flag, and `isOpen()` simply inverts that flag.

## Dependencies
It depends on `dap/io.h` and standard containers and memory/string utilities. There are no external runtime dependencies.

## Integration Points
The type fits anywhere a `Reader` or `Writer` is required. In this subset it is not directly referenced by tests, but it matches the same abstract I/O contract used by session framing and socket transports.

## Risks
There is no synchronization, so it is not safe for concurrent use. `read()` returns `0` once `closed` is true even if buffered data remains, which makes close a hard EOF rather than a graceful drain. The implementation rebuilds the backing string on every read, which is simple but inefficient for large buffers.

## Test/Build Signals
There is no dedicated test file in this work item, so validation is currently by compilation and by any indirect consumers elsewhere in the project. The narrow implementation surface keeps build risk low.
