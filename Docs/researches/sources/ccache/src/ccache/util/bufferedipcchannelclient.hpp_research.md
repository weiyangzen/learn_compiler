# Research: sources/ccache/src/ccache/util/bufferedipcchannelclient.hpp

## Purpose
Implements a buffered wrapper around a transport-specific IPC channel client to make small reads efficient.

## Important APIs/data structures
The main template is `util::BufferedIpcChannelClient<Transport>`, which implements the `IpcChannelClient` interface. It stores a transport instance and an internal `util::Bytes` buffer sized by `k_buffer_size = 256`.

## Control flow
`connect` and `send` forward directly to the underlying transport. `receive` first drains any internal buffered bytes, then either reads directly into the caller buffer for large requests or refills the internal buffer for small requests before copying out. `close` clears the buffer and closes the transport.

## Dependencies
Depends on `util::Bytes`, `util::IpcChannelClient`, `util::expected`, and a transport type that implements the same connect/send/receive/close surface.

## Integration points
The remote helper `Client` uses this wrapper around either `UnixSocketClient` or `WinNamedPipeClient`, so helper IPC performance and framing reliability depend on it.

## Risks
The wrapper optimizes small reads but changes buffering behavior, so transports must tolerate being asked for larger chunks than the caller requested. Any bug in partial-read handling would corrupt higher-level protocol framing.

## Test/build signals
The implementation is fully inline and deterministic, making it suitable for transport-agnostic protocol tests. The direct-read fast path for large buffers is an explicit performance optimization signal.
