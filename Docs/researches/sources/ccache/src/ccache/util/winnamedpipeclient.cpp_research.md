# Research: sources/ccache/src/ccache/util/winnamedpipeclient.cpp
## Purpose
`winnamedpipeclient.cpp` implements timeout-aware named-pipe IPC for Windows using overlapped I/O and explicit wait objects.

## Important APIs/Data Structures
Important functions are `connect`, `send`, `receive`, `close`, and `do_close`. The implementation uses `CreateFileA`, `WaitNamedPipeA`, `WriteFile`, `ReadFile`, `OVERLAPPED`, `CreateEvent`, `WaitForSingleObject`, `CancelIo`, and `GetOverlappedResult`.

## Control Flow
`connect` repeatedly attempts to open the pipe until success, non-busy permanent error, or elapsed-time timeout. `send` loops over the input buffer, creating an event per overlapped write, waiting up to the remaining timeout, and cancelling on timeout. `receive` performs one overlapped read, waits for completion, maps `ERROR_BROKEN_PIPE` to peer-closed semantics, and returns the byte count. `close` closes the handle if it is valid.

## Dependencies
It depends on `error.hpp`, `format.hpp`, `wincompat.hpp`, and Win32 timing/I/O APIs.

## Integration Points
This is the Windows implementation behind the shared IPC client abstraction. Error messages use the util-level Windows error formatter.

## Risks
Every send/receive allocates a kernel event handle, so resource cleanup is critical. Timeout handling also depends on correct cancellation and overlapped-result processing.

## Test/Build Signals
Key signals are busy-pipe retry, overlapped I/O timeout behavior, correct peer-close reporting, and large-buffer chunking to stay within `DWORD` limits.
