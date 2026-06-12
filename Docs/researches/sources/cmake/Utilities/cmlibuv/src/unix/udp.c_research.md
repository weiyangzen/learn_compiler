# Research: sources/cmake/Utilities/cmlibuv/src/unix/udp.c

## Purpose
Implements Unix libuv UDP transport internals: socket creation/binding/connection, receive loops, queued sends, multicast/source-membership controls, socket option tuning, and close/endgame handling.

## Important APIs/data structures
- Lifecycle and event entry points: `uv__udp_init_ex`, `uv__udp_bind`, `uv__udp_connect`, `uv__udp_disconnect`, `uv__udp_close`, `uv__udp_finish_close`, `uv__udp_io`.
- Receive path: `uv__udp_recv_start`, `uv__udp_recv_stop`, `uv__udp_recvmsg`, `uv__udp_recvmmsg`, Linux-only `uv__udp_recvmsg_errqueue`.
- Send path: `uv__udp_send`, `uv__udp_try_send`, `uv__udp_try_send2`, `uv__udp_sendmsg`, `uv__udp_sendmsgv`, `uv__udp_sendmsg1`.
- Membership and socket configuration: `uv_udp_set_membership`, `uv_udp_set_source_membership`, `uv_udp_set_broadcast`, `uv_udp_set_ttl`, `uv_udp_set_multicast_ttl`, `uv_udp_set_multicast_loop`, `uv_udp_set_multicast_interface`.
- Core state lives on `uv_udp_t`: `io_watcher.fd`, `write_queue`, `write_completed_queue`, `send_queue_size`, `send_queue_count`, `alloc_cb`, `recv_cb`, and flags such as `UV_HANDLE_BOUND`, `UV_HANDLE_IPV6`, `UV_HANDLE_UDP_CONNECTED`, `UV_HANDLE_UDP_RECVMMSG`, `UV_HANDLE_UDP_PROCESSING`.

## Control flow
Initialization via `uv__udp_init_ex` optionally allocates a socket for a fixed domain, initializes the libuv handle and I/O watcher, and sets up write queues. Binding goes through `uv__udp_bind`, which validates flags, lazily creates the socket if needed, applies `REUSEADDR`, `REUSEPORT`, IPv6-only mode, and Linux `IP_RECVERR`/`IPV6_RECVERR`, then calls `bind` and sets handle flags.

The receive path begins in `uv__udp_io`. `POLLIN` dispatches to `uv__udp_recvmsg`; Linux `POLLERR` triggers an error-queue read. `uv__udp_recvmsg` repeatedly asks the user allocator for a datagram buffer, then either batches via `recvmmsg`/`recvmsg_x` or performs a single `recvmsg`. Each successful packet is reported through `recv_cb`, truncation maps to `UV_UDP_PARTIAL`, Linux error-queue packets map to `UV_UDP_LINUX_RECVERR`, and a final `UV_UDP_MMSG_FREE` callback tells the caller to release a multi-message buffer.

The send path queues `uv_udp_send_t` requests in `write_queue`. `uv__udp_send` registers the request, copies buffers, bumps queue counters, and if the queue was previously empty tries an immediate nonblocking send through `uv__udp_sendmsg`. That helper batches up to 20 requests via `sendmmsg`/`sendmsg_x` where available, moves completed requests to `write_completed_queue`, and feeds the loop if further completion processing is required. `uv__udp_run_completed` decrements queue metrics, frees copied buffer arrays, unregisters active requests, and invokes user callbacks.

Shutdown is two-phase. `uv__udp_close` stops watcher activity and closes the fd. `uv__udp_finish_close` cancels queued sends with `UV_ECANCELED`, runs completions, clears callbacks, and leaves close callback ownership to the generic handle layer.

## Dependencies
- Public/internal headers: `uv.h`, `internal.h`.
- Unix socket APIs: `socket`, `bind`, `connect`, `recvmsg`, `recvmmsg`, `sendmsg`, `sendmmsg`, `setsockopt`, `getsockname`, `getpeername`.
- Internal loop/I/O machinery: `uv__io_init/start/stop/feed/close`, `uv__handle_start/stop`, `uv__req_init/register/unregister`, `uv__queue_*`, `uv__count_bufs`, `uv__socket`, `uv__nonblock`, `uv__fd_exists`, `uv__getsockpeername`.

## Integration points
- Public wrappers in `uv-common.c` validate user-facing UDP calls and then delegate here.
- Uses the shared handle flags and request accounting macros from `uv-common.h`.
- Integrates with the event loop through `uv__io_t` watcher callbacks and the handle endgame path.
- Multicast helpers depend on `uv_ip4_addr` and `uv_ip6_addr` from common code.

## Risks
- The file is highly platform-specialized; `SO_REUSEPORT`, `recvmmsg`, error queue support, and source-specific multicast behavior differ significantly by OS.
- Send queue accounting is subtle: requests can live in `write_completed_queue` after `write_queue` empties, so callers inspecting queue size/count must respect completion timing.
- Receive callbacks can stop or close the handle mid-loop; the code guards for this, but reentrancy remains a key maintenance hazard.
- Connection/disconnection semantics vary across Unix kernels; `uv__udp_disconnect` explicitly encodes OS-specific tolerance for `AF_UNSPEC` disconnects.

## Test/build signals
- Extensive `#if` branches for Linux, FreeBSD, Apple, Solaris/QNX/MVS, BSD variants, Android, GNU/Hurd, and PASE indicate portability regression risk.
- Assertions cover queue-processing invariants and handle state transitions, suggesting debug builds are expected to catch corruption early.
- Bootstrap gating is minimal here, so non-bootstrap Unix builds should exercise nearly the entire file.
