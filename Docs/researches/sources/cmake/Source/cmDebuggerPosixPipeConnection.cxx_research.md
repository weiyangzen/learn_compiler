# Research: sources/cmake/Source/cmDebuggerPosixPipeConnection.cxx

## Purpose
Implements the POSIX transport used by the CMake debugger for local DAP communication over Unix-domain sockets. It provides both server and client reader/writer wrappers for production use and tests.

## Important APIs/Data Structures
Important classes are `cmDebuggerPipeConnection_POSIX` and `cmDebuggerPipeClient_POSIX`. Key methods include `StartListening`, `WaitForConnection`, `GetReader`, `GetWriter`, `read`, `write`, `close`, and the client-only `ShutdownForTesting` plus the `StartedListening` promise used for synchronization in tests.

## Control Flow
The server creates a Unix socket, binds the requested name, begins listening, and later accepts a single connection before handing itself out as both DAP reader and writer. Both server and client wrappers implement `dap::ReaderWriter` by forwarding to blocking `read`/`write` syscalls, treating EOF or errors as connection shutdown and cleaning up descriptors.

## Dependencies
Depends on POSIX socket APIs, `unistd`, `sys/un.h`, `sys/socket.h`, and `cppdap` IO abstractions. The implementation is compiled only on non-Windows platforms.

## Integration Points
`cmDebuggerAdapter` consumes this transport through the abstract `cmDebuggerConnection` interface. The separate client type is primarily a test utility for exercising the adapter from within the source tree.

## Risks
The code manages raw file descriptors manually, so cleanup ordering and concurrent close/read behavior are the main hazards. It also assumes a single accepted connection and uses pathname binding semantics that can fail if the socket name is already in use or too long.

## Test/Build Signals
The explicit test hooks, especially `StartedListening` and `ShutdownForTesting`, are strong signals that this transport is intended for automated debugger tests. Platform gating means build coverage should include at least one POSIX environment.
