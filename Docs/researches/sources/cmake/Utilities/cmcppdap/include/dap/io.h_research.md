# Research: sources/cmake/Utilities/cmcppdap/include/dap/io.h

## Purpose
This header defines the abstract byte-stream I/O interfaces used by cppdap, along with factory/helper functions for combining, wrapping, spying on, and formatting stream traffic.

## Important APIs/Data Structures
The key interfaces are `Closable`, `Reader`, `Writer`, and `ReaderWriter`. Important helper APIs are `ReaderWriter::create`, `pipe()`, `file(FILE*, bool)`, `file(const char*)`, `spy(...)` for both readers and writers, and `writef(...)`.

## Control Flow
The header specifies behavioral contracts rather than implementations. Reads are blocking until at least one byte is read or the stream closes. Writes return success/failure. `ReaderWriter::create` conceptually delegates to distinct reader and writer objects; `pipe()` creates an internally buffered loopback channel; `spy()` mirrors traffic into a second writer with prefixes for diagnostics.

## Dependencies
It includes `<stddef.h>`, `<stdio.h>`, `<memory>`, and `<utility>`.

## Integration Points
These interfaces are the transport abstraction used by higher cppdap layers such as content streams, sockets, and sessions. `network.h` forward-declares `ReaderWriter` specifically to expose TCP connections in terms of this interface family.

## Risks
This API uses virtual methods and shared ownership, so lifetime and blocking behavior depend entirely on concrete implementations elsewhere. The header promises that closing either end of a `pipe()` closes both, which is subtle and can affect shutdown semantics in callers that assume half-close behavior.

## Test/Build Signals
The presence of spy wrappers and `writef()` suggests that diagnostic logging and protocol tracing are expected parts of integration testing. Since this file is interface-only, meaningful validation lives in the implementations referenced from `cmcppdap`’s source list.
