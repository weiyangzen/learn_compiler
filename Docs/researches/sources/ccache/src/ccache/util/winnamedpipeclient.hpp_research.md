# Research: sources/ccache/src/ccache/util/winnamedpipeclient.hpp
## Purpose
This header declares the Windows named-pipe transport implementing the `IpcChannelClient` interface.

## Important APIs/Data Structures
The class provides `connect`, `send`, `receive`, `close`, and private `do_close`, storing the pipe handle as `void* m_handle`.

## Control Flow
The destructor closes the handle through `do_close`. Actual connection and timeout logic is implemented in `winnamedpipeclient.cpp`.

## Dependencies
It depends on `expected.hpp`, `filesystem.hpp`, `ipcchannelclient.hpp`, and `noncopyable.hpp`.

## Integration Points
This is the Windows peer to `UnixSocketClient`, allowing platform-specific transports behind the same IPC abstraction.

## Risks
The `void*` handle storage hides the Win32 type from the header but also removes type safety. As with the Unix client, higher layers still own protocol framing.

## Test/Build Signals
The header’s main signal is interface compatibility with `IpcChannelClient`. Runtime behavior is defined in the implementation file.
