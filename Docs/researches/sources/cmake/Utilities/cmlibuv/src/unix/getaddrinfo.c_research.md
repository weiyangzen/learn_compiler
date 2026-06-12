# Research: sources/cmake/Utilities/cmlibuv/src/unix/getaddrinfo.c

## Purpose
Implements asynchronous and synchronous DNS/address resolution helpers around `getaddrinfo(3)` plus interface-index-to-name utilities.

## Important APIs/data structures
- Public entry points: `uv_getaddrinfo`, `uv_freeaddrinfo`, `uv_if_indextoname`, `uv_if_indextoiid`.
- Internal helpers: `uv__getaddrinfo_translate_error`, `uv__getaddrinfo_work`, `uv__getaddrinfo_done`.
- Main request structure: `uv_getaddrinfo_t` with `work_req`, `loop`, `cb`, copied `hostname/service/hints`, `addrinfo`, and `retcode`.

## Control flow
- `uv_getaddrinfo` validates input, optionally converts hostnames through IDNA ASCII normalization (except on `__MVS__`), copies `hints`, `service`, and `hostname` into one heap allocation, and initializes the request.
- With a callback, the request is submitted to the work queue as `UV__WORK_SLOW_IO`; without one, `uv__getaddrinfo_work` and `uv__getaddrinfo_done` run inline.
- `uv__getaddrinfo_work` calls `getaddrinfo` and converts `EAI_*` results into libuv error codes via `uv__getaddrinfo_translate_error`.
- `uv__getaddrinfo_done` unregisters the request, frees the copied argument block in the same order it was packed, maps cancelation to `UV_EAI_CANCELED`, and invokes the callback.
- `uv_freeaddrinfo` delegates to system `freeaddrinfo`.
- `uv_if_indextoname` wraps `if_indextoname`, reports required buffer size through `*size`, and returns `UV_ENOBUFS` when the caller buffer is too small. `uv_if_indextoiid` aliases that behavior.

## Dependencies
- Internal helpers from `internal.h` and `idna.h`.
- System DNS/network APIs: `getaddrinfo`, `freeaddrinfo`, `if_indextoname`, `netdb.h` `EAI_*` constants.

## Integration points
- Used by the public libuv networking API for async DNS lookups and by IPv6 scope/interface name helpers.
- Shares the generic loop work queue and request registration model with other async libuv operations.

## Risks
- Ownership of the packed `hostname/service/hints` buffer relies on the exact cleanup order mirrored in `uv__getaddrinfo_done`.
- Error translation assumes all reachable `EAI_*` values are covered; unknown values abort.
- IDNA conversion uses a fixed 256-byte ASCII buffer before request packing, so oversized/invalid hostnames fail early through the converter.
- The MVS special case means behavior differs across platforms.

## Test/build signals
- Build signals: platform-conditioned `EAI_*` handling suggests portability coverage is important.
- Tests should cover sync vs async behavior, cancelation, IDNA hostnames, null hostname/service validation, small `if_indextoname` buffers, and propagation of resolver failures.
