# Research: sources/ccache/src/ccache/util/unixsocketclient.cpp
## Purpose
`unixsocketclient.cpp` implements nonblocking, timeout-aware Unix domain socket connect/send/receive behavior under the `IpcChannelClient` interface.

## Important APIs/Data Structures
Key functions are `connect`, `send`, `receive`, `close`, and `do_close`. The implementation uses `poll`, `fcntl(O_NONBLOCK)`, `getsockopt(SO_ERROR)`, and `recv`/`send`.

## Control Flow
`connect` rejects duplicate connections and overlong socket paths, creates a nonblocking socket, starts `connect`, and when it gets `EINPROGRESS`/`EAGAIN`, waits with `poll(POLLOUT)` until completion or timeout, then checks `SO_ERROR`. `send` loops until all bytes are written, polling for writability on `EAGAIN` and tracking elapsed time against the caller-supplied timeout. `receive` polls for readability, then performs one `recv`, translating timeout, closed-peer, and unexpected would-block conditions into `IpcError`.

## Dependencies
It depends on `format.hpp`, POSIX socket headers, `poll.h`, `fcntl.h`, and standard errno/chrono/string headers.

## Integration Points
This is the Unix transport implementation behind the abstract IPC client contract; higher layers can swap it with the Windows named-pipe client through polymorphism.

## Risks
The implementation is byte-stream oriented and does not handle framing. It also assumes poll-readiness usually prevents `EAGAIN` on receive, treating that case as an error because it should be rare.

## Test/Build Signals
Behavioral coverage should include connection timeout, send timeout under backpressure, receive timeout, peer close, and long endpoint-path rejection.
