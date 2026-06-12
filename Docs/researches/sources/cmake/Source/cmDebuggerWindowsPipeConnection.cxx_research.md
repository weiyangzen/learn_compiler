# Research: sources/cmake/Source/cmDebuggerWindowsPipeConnection.cxx

## Purpose
Implements the Windows named-pipe transport used by CMake's debugger adapter. The file provides both the server-side connection class and a small client helper for tests or local attachment paths.

## Important APIs/Data Structures
- `cmDebugger::DuplexPipe_WIN32`: wraps a pipe `HANDLE` plus overlapped read/write events.
- `cmDebuggerPipeConnection_WIN32::StartListening`, `WaitForConnection`, `read`, `write`, `close`.
- `cmDebuggerPipeClient_WIN32::WaitForConnection`, `read`, `write`, `close`.
- `GetErrorMessage(DWORD)`: converts Win32 errors into debugger-facing strings.

## Control Flow
`StartListening` creates an overlapped duplex named pipe and stores it in `pipes`. `WaitForConnection` completes `ConnectNamedPipe`; failed handshakes close the connection. Read/write calls delegate to `DuplexPipe_WIN32`, and any zero-byte read or failed write tears the connection down to keep the transport state consistent.

## Dependencies
Depends on Win32 pipe APIs such as `CreateNamedPipeA`, `CreateFileA`, `ReadFile`, `WriteFile`, `GetOverlappedResult`, and `FormatMessageA`. It also depends on `dap::ReaderWriter`, `cmDebuggerConnection`, and `cmStrCat`.

## Integration Points
This is the concrete `_WIN32` debugger transport behind the alias `cmDebuggerPipeConnection`. `GetReader` and `GetWriter` expose the same object to the DAP stack, and `StartedListening` is a synchronization hook for tests.

## Risks
Event-handle lifetime is manual, so partial initialization or repeated `close` paths must stay correct. Overlapped I/O failures are collapsed into connection closure, which is robust but can hide root-cause detail. The implementation is Windows-only and assumes named-pipe semantics such as `ERROR_IO_PENDING` and `ERROR_PIPE_CONNECTED`.

## Test/Build Signals
The file is compiled only under `_WIN32`. `StartedListening` and `ShutdownForTesting` indicate explicit unit-test coordination paths, while the client helper comments say production code should not depend on the client wrapper.
