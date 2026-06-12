# Research: sources/cmake/Utilities/cmlibuv/src/unix/getnameinfo.c

## Purpose
Implements reverse name resolution around `getnameinfo(3)` for libuv, with both async threadpool and synchronous execution modes.

## Important APIs/data structures
- Public entry point: `uv_getnameinfo`.
- Internal helpers: `uv__getnameinfo_work`, `uv__getnameinfo_done`.
- Main request structure: `uv_getnameinfo_t` containing copied `sockaddr` storage, host/service output buffers, flags, work request, loop pointer, and callback.

## Control flow
- `uv_getnameinfo` validates that `req` and `addr` are present and only accepts `AF_INET` or `AF_INET6`.
- It copies the supplied socket address into `req->storage`, initializes the request metadata, and either:
  - submits `uv__getnameinfo_work` to the slow I/O queue when a callback is provided, or
  - runs work and completion inline for synchronous use.
- `uv__getnameinfo_work` chooses the correct sockaddr length from `ss_family`, calls `getnameinfo`, and converts the system result with `uv__getaddrinfo_translate_error`.
- `uv__getnameinfo_done` unregisters the request, maps cancellation to `UV_EAI_CANCELED`, exposes `host` and `service` only on success, and invokes `getnameinfo_cb`.

## Dependencies
- Depends on `uv__getaddrinfo_translate_error` from `getaddrinfo.c`, so error mapping is intentionally shared between forward and reverse resolution.
- Uses libuv work queue helpers and standard `getnameinfo`.

## Integration points
- Public networking consumers can resolve socket addresses back to names without blocking the loop.
- Shares the generic request lifecycle and cancellation behavior with other libuv async operations.

## Risks
- Only IPv4 and IPv6 are accepted; any other family is a hard `UV_EINVAL`.
- The worker aborts if `ss_family` is neither `AF_INET` nor `AF_INET6`, so request initialization must stay consistent.
- Callback result pointers alias internal fixed-size buffers, so consumers must copy strings if they need them after request lifetime.

## Test/build signals
- Tests should cover sync and async use, cancelation, invalid families, numeric-host/numeric-service flags, and reverse lookup failures.
- Build behavior is simple, but correctness depends on linking with the shared error-translation logic from the neighboring resolver implementation.
