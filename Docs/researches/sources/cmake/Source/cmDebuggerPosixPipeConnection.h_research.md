# Research: sources/cmake/Source/cmDebuggerPosixPipeConnection.h

## Purpose
Declares the POSIX debugger transport classes used to carry DAP traffic over Unix-domain sockets. It exposes both the server-side connection implementation and a lightweight client helper.

## Important APIs/Data Structures
The main types are `cmDebuggerPipeConnection_POSIX`, aliased publicly as `cmDebuggerPipeConnection`, and `cmDebuggerPipeClient_POSIX`, aliased as `cmDebuggerPipeClient`. The server implements both `cmDebuggerConnection` and `dap::ReaderWriter`, while the client implements only `dap::ReaderWriter` and adds `ShutdownForTesting`.

## Control Flow
A server instance listens and accepts one connection, then supplies itself as both reader and writer to the adapter. Test code can create a client, connect to the socket, and drive the session directly.

## Dependencies
Uses futures/promises, memory helpers, `sys/un.h`, `cppdap/io.h`, and the adapter's connection interface. All declarations are inside a non-Windows conditional.

## Integration Points
The alias types make this header the platform-selected transport for debugger startup on POSIX. It is also a likely include for debugger transport tests.

## Risks
Transport behavior is platform-specific and absent on Windows, so higher-level code must choose an alternative there. The API exposes low-level socket-backed reader/writer semantics without any reconnection or multiplexing support.

## Test/Build Signals
Conditional compilation itself is a build signal. Functional behavior is validated by adapter/transport integration tests that use the declared client helper.
