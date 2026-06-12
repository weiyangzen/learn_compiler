# Research: sources/ccache/src/ccache/util/unixsocketclient.hpp
## Purpose
This header declares the Unix-domain-socket implementation of the generic `IpcChannelClient` transport interface.

## Important APIs/Data Structures
The class exposes `connect`, `send`, `receive`, `close`, and a private `do_close`, with `m_fd` holding the live socket descriptor.

## Control Flow
The class is move-disabled through `NonCopyable` and destructor-driven cleanup delegates to `do_close`. Timeout-aware behavior is implemented in `unixsocketclient.cpp`.

## Dependencies
It depends on `expected.hpp`, `filesystem.hpp`, `ipcchannelclient.hpp`, and `noncopyable.hpp`.

## Integration Points
Any Unix-side IPC feature in ccache can depend on this class through the `IpcChannelClient` interface.

## Risks
The interface is stream-oriented and does not provide message framing. Callers need to supply timeout values and manage protocol-level buffering above it.

## Test/Build Signals
Build success depends on the shared IPC interface contract. Runtime validation belongs in the socket implementation.
