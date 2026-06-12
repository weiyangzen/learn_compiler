# Research: sources/cmake/Utilities/cmcppdap/src/socket.h

## Purpose
This header declares the public socket transport wrapper used by cppdap for TCP communication. It exposes a small listening/connecting API while hiding the shared implementation details.

## Important APIs/Data Structures
The exported type is `dap::Socket`, with a forward-declared nested `Shared` implementation. Public methods are static `connect(const char* address, const char* port, uint32_t timeoutMillis)`, the listening constructor `Socket(const char*, const char*)`, `isOpen()`, `accept()`, and `close()`.

## Control Flow
The header is declarative, but it defines the lifecycle expected by callers: construct a server socket, call `accept()` for a `ReaderWriter`, or call the static `connect()` helper for a client-side `ReaderWriter`. Callers then use the returned transport through the abstract I/O interface.

## Dependencies
It includes `dap/io.h` for `ReaderWriter` and standard `<memory>` and `<atomic>` headers. The concrete behavior lives in `socket.cpp`.

## Integration Points
`session.cpp` can use sockets as a transport because the socket API returns the same abstract `ReaderWriter` interface as in-memory pipes. `socket_test.cpp` is the direct consumer in this subset.

## Risks
The header exposes only synchronous APIs, so callers may assume more general transport guarantees than the implementation provides, particularly around partial writes and address-family support. Because the underlying implementation is shared-pointer based, lifetime and shutdown behavior depend on all holders cooperating.

## Test/Build Signals
The associated implementation is covered by `socket_test.cpp`. Build integration is straightforward because the header surface is small and transport objects are abstracted behind `ReaderWriter`.
