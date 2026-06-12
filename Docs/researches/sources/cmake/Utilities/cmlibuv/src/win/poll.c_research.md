# Research: sources/cmake/Utilities/cmlibuv/src/win/poll.c

## Purpose
This file implements `uv_poll_t` on Windows. It monitors socket readiness using a preferred fast path based on AFD/MSAFD polling with IOCP integration, and falls back to a slower worker-thread `select()` strategy when the socket provider does not support the fast mechanism.

## Important APIs/data structures
- Public APIs: `uv_poll_init`, `uv_poll_init_socket`, `uv_poll_start`, `uv_poll_stop`.
- Internal lifecycle helpers: `uv__poll_set`, `uv__process_poll_req`, `uv__poll_close`, `uv__poll_endgame`.
- Fast-path helpers: `uv__fast_poll_create_peer_socket`, `uv__fast_poll_get_peer_socket`, `uv__fast_poll_submit_poll_req`, `uv__fast_poll_process_poll_req`.
- Slow-path helpers: `uv__slow_poll_thread_proc`, `uv__slow_poll_submit_poll_req`, `uv__slow_poll_process_poll_req`.
- Shared static state: `uv_msafd_provider_ids`, `overlapped_dummy_`, `afd_poll_info_dummy_`, and the one-time initializer around the dummy OVERLAPPED.
- `uv_poll_t` fields used here: `socket`, `peer_socket`, `events`, `poll_cb`, `submitted_events_1/2`, `mask_events_1/2`, `poll_req_1/2`, `afd_poll_info_1/2`, and `flags`.

## Control flow
- `uv_poll_init` converts a CRT fd to a socket and forwards to `uv_poll_init_socket`.
- `uv_poll_init_socket` forces the socket nonblocking, optionally resolves a base socket with `SIO_BASE_HANDLE`, initializes the handle, obtains protocol info, and decides between fast and slow polling by checking whether the provider is one of the known MSAFD providers for which a peer socket can be created and attached to the loop IOCP.
- `uv_poll_start` and `uv_poll_stop` both route through `uv__poll_set`, which records the interest mask and callback, updates active-handle state, and submits one or more poll requests if needed.
- Fast mode builds an `AFD_POLL_INFO` request, submits it with `uv__msafd_poll`, and on completion translates kernel readiness flags into `UV_READABLE`, `UV_WRITABLE`, and `UV_DISCONNECT`.
- Slow mode queues a worker-thread `select()` call with a three-minute timeout, stores the reported readiness bits in `InternalHigh`, and posts completion back to the loop.
- `uv__process_poll_req` dispatches completion to the correct fast or slow processor, which may fire the user callback, resubmit another request, or queue endgame if the handle is closing and no submissions remain.
- `uv__poll_close` marks the handle closing. If fast-mode submissions are outstanding, it forces them to return by issuing a unique exclusive `AFD_POLL_ALL` request using dummy buffers/overlapped state.
- `uv__poll_endgame` performs final generic handle close once both submission slots are idle.

## Dependencies
- `uv.h`, `internal.h`, `handle-inl.h`, and `req-inl.h`.
- Winsock socket and provider APIs including `getsockopt`, `WSAIoctl`, `ioctlsocket`, and `select`.
- Windows AFD polling support via `uv__msafd_poll` and `AFD_POLL_INFO`.
- One-time initialization via `uv_once`.

## Integration points
- `handle.c` dispatches poll-handle close into `uv__poll_close`.
- The loop provides IOCP ownership and caches provider-specific peer sockets in `loop->poll_peer_sockets`.
- The code depends on shared request-completion handling conventions used by the rest of the Windows backend.
- Consumers receive libuv-style readiness callbacks even though the underlying implementations differ radically between fast and slow mode.

## Risks
- Fast-path correctness depends on Windows provider identity matching the hard-coded MSAFD GUID list.
- Two outstanding submission slots and event masking avoid duplicate reporting, but that state machine is subtle and easy to break.
- Slow polling uses thread-pool `select()` with a long timeout as a fallback for close races; it is less precise and more resource-intensive than the AFD path.
- `uv_poll_t` only operates on sockets here; misuse with arbitrary fds would fail after CRT-handle conversion or Winsock calls.
- Close cancellation is asymmetric: slow mode waits for worker completions naturally, while fast mode actively pokes AFD to flush requests.

## Test/build signals
- Successful Windows builds require AFD poll declarations, Winsock APIs, and loop support for cached peer sockets.
- The explicit fast/slow split suggests tests should cover both provider classes, especially environments where `SO_PROTOCOL_INFOW` does not map to a known MSAFD provider.
- Poll tests should verify close-while-pending, disconnect signaling, duplicate-submission masking, and callback suppression after `uv_poll_stop`.
- The `SIO_BASE_HANDLE` probe and nonblocking enforcement are concrete integration points that socket initialization tests can validate.
