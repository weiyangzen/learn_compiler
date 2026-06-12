# Research: sources/ccache/src/ccache/util/ipcchannelclient.hpp
## Purpose
This header defines the abstraction for timeout-aware IPC clients. It provides a common interface that both Unix domain sockets and Windows named pipes can implement.

## Important APIs/Data Structures
`IpcError` carries both a `Failure` classification (`error` vs `timeout`) and a message. `IpcChannelClient` is an abstract base class with `connect`, `send`, `receive`, and `close` virtual methods using `tl::expected`.

## Control Flow
The file is declarative. The key control-flow design choice is that timeouts are not folded into generic errors; they are modeled explicitly so callers can distinguish retryable transient failures from permanent failures.

## Dependencies
It depends on `tl::expected`, `std::chrono`, `std::span`, and `std::string`. There are no implementation-specific platform headers here.

## Integration Points
`UnixSocketClient` and `WinNamedPipeClient` both inherit from this interface. Any higher-level remote-storage or daemon client code can depend on the interface instead of platform-specific transport classes.

## Risks
The base class does not define framing or message protocol semantics, only transport operations. Callers still need to handle partial sends, receive sizing, and connection lifecycle correctly.

## Test/Build Signals
As an interface header, its main signal is that both platform-specific client implementations compile cleanly against the same contract and error type.
