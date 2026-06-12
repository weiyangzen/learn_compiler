# Research: sources/cmake/Utilities/cmlibuv/src/win/getnameinfo.c

## Purpose
This file implements Windows reverse name resolution for libuv via `uv_getnameinfo`. It wraps `GetNameInfoW`, converts host/service output from UTF-16 to UTF-8, and routes completion through libuv's work queue so the API matches libuv's async request model.

## Important APIs/data structures
- Public entry point: `uv_getnameinfo`.
- Worker helpers: `uv__getnameinfo_work`, `uv__getnameinfo_done`.
- Windows API fallback declaration: `GetNameInfoW` is declared locally when headers do not provide the macro.
- Request state in `uv_getnameinfo_t`: `storage`, `flags`, `host`, `service`, `retcode`, `loop`, `work_req`, `getnameinfo_cb`.

## Control flow
- `uv_getnameinfo` validates the request and address, accepts only `AF_INET` and `AF_INET6`, and copies the supplied socket address into `req->storage`.
- The request is initialized, registered with the loop, and configured with the callback, flags, and zeroed return code.
- Async mode submits `uv__getnameinfo_work` as `UV__WORK_SLOW_IO`; sync mode calls `uv__getnameinfo_work` and `uv__getnameinfo_done` inline.
- `uv__getnameinfo_work` calls `GetNameInfoW` over the copied sockaddr storage. On success it converts both host and service buffers into UTF-8 fixed-size arrays inside the request.
- If any Windows or UTF conversion step fails, the worker records a translated error in `req->retcode`.
- `uv__getnameinfo_done` unregisters the request, converts cancellation into `UV_EAI_CANCELED`, and only exposes `host`/`service` pointers to the callback when `retcode == 0`.

## Dependencies
- `uv.h`, `internal.h`, and `req-inl.h` for request infrastructure.
- Windows sockets name-resolution support via `GetNameInfoW` and `WSAGetLastError`.
- `uv__getaddrinfo_translate_error` for consistent `UV_EAI_*` mapping with `getaddrinfo.c`.
- UTF conversion helper `uv__copy_utf16_to_utf8`.

## Integration points
- This file complements `getaddrinfo.c`; both share the same async work model and error vocabulary.
- The request is driven by the libuv loop registration and work-queue plumbing, so completion behavior matches other Windows async requests.
- Callers receive stable pointers only during callback execution because the data lives inside the request structure itself.

## Risks
- Output buffers are fixed-size arrays in the request, so the implementation depends on `NI_MAXHOST`/`NI_MAXSERV` and conversion helpers behaving consistently with Windows output limits.
- The function only accepts IPv4 and IPv6 sockaddr families; other caller-supplied address families fail immediately with `UV_EINVAL`.
- Errors from `GetNameInfoW` are translated through `uv__getaddrinfo_translate_error`, so any mismatch there affects reverse lookup behavior too.
- Sync mode still registers and unregisters the request, which keeps semantics aligned but means cleanup assumptions must match async behavior.

## Test/build signals
- Successful Windows builds require `GetNameInfoW` availability or compatibility with the local fallback declaration.
- The explicit `AF_INET`/`AF_INET6` branches suggest tests should cover both families plus invalid family rejection.
- Because the worker performs UTF-16 to UTF-8 conversion, reverse lookups with non-ASCII results are a direct validation target.
- Cancellation and synchronous-call behavior are both visible in this file and should be covered if the surrounding test suite exercises `uv_getnameinfo`.
