# Research: sources/cmake/Utilities/cmcppdap/include/dap/network.h

## Purpose
This header declares the TCP networking entry points for cppdap: a client connector and an abstract server interface.

## Important APIs/Data Structures
The key APIs are `dap::net::connect()` and `dap::net::Server`. `Server` exposes `create()`, two overloads of `start()`, and `stop()`, plus callback types `OnError` and `OnConnect`.

## Control Flow
`connect()` attempts to open a TCP connection to an address/port and can enforce a timeout in milliseconds. The server side is callback-driven: `Server::create()` constructs an implementation, `start()` begins listening and invokes the supplied connection callback for each accepted stream, and `stop()` shuts listening down and is also implied by destruction. The default error callback is `ignoreErrors()`, a no-op static helper.

## Dependencies
The file includes `<functional>`, `<memory>`, and `<stdint.h>`, and forward-declares `ReaderWriter`.

## Integration Points
This is the bridge from the abstract I/O layer in `io.h` to real TCP sockets. Consumers of cppdap networking receive connections and client handles as `std::shared_ptr<ReaderWriter>`, keeping the transport API consistent with the rest of the library.

## Risks
The interface is intentionally sparse: it does not expose backlog sizing, address-family control, or asynchronous status beyond callbacks and boolean success. Using `ignoreErrors()` by default can hide connection problems if callers forget to supply an error handler.

## Test/Build Signals
The platform-specific socket libraries linked in `cmcppdap/CMakeLists.txt` are the build-side counterpart of this header. The timeout parameter and localhost-specific `start(int port, ...)` overload indicate both local test-server and remote-client use cases.
