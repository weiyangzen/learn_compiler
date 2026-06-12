# Research: sources/cmake/Source/cmDebuggerWindowsPipeConnection.h

## Purpose
Declares the Windows debugger pipe transport classes that bridge CMake's debugger connection abstraction with `cppdap` reader/writer interfaces.

## Important APIs/Data Structures
- `DuplexPipe_WIN32`: owns the raw pipe handle and overlapped state.
- `cmDebuggerPipeConnection_WIN32`: server-side `dap::ReaderWriter` plus `cmDebuggerConnection`.
- `cmDebuggerPipeClient_WIN32`: client-side `dap::ReaderWriter` helper.
- Public methods include `StartListening`, `WaitForConnection`, `GetReader`, `GetWriter`, `isOpen`, `read`, `write`, and `close`.

## Control Flow
The header defines the lifecycle contract rather than implementation details: create the connection object, call `StartListening`, wait for the client handshake, then route DAP traffic through `read` and `write`. Both server and client classes expose `isOpen`/`close` so higher layers can manage shutdown uniformly.

## Dependencies
Includes `<windows.h>`, synchronization primitives, futures, and `<cm3p/cppdap/io.h>`. It also relies on `cmDebuggerAdapter.h` for the abstract debugger connection interface.

## Integration Points
The `using cmDebuggerPipeConnection = cmDebuggerPipeConnection_WIN32;` alias lets other code refer to a platform-neutral debugger pipe type. `std::enable_shared_from_this` supports returning self-backed reader and writer shared pointers.

## Risks
The API exposes raw Windows behavior to the implementation layer, so misuse of `WaitForConnection` or lifetime ordering can invalidate the underlying handle. The promise member is test-oriented state that must only be fulfilled once.

## Test/Build Signals
The entire declaration block is behind `_WIN32`, so non-Windows builds should exclude it cleanly. Comments explicitly call out unit-test synchronization and a test-only shutdown helper on the client.
