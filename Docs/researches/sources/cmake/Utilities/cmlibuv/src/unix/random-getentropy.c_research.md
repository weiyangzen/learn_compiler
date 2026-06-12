# Research: sources/cmake/Utilities/cmlibuv/src/unix/random-getentropy.c

## Purpose
Wraps the optional `getentropy()` libc entry point as a libuv random backend with runtime symbol discovery.

## Important APIs/Data Structures
- `uv__random_getentropy_init()` resolves `getentropy` through `dlsym(RTLD_DEFAULT, "getentropy")`.
- `uv__random_getentropy()` is the exported backend and chunks requests to respect the API's 256-byte maximum.
- Static state consists of one function pointer and a `uv_once_t`.

## Control Flow
- First call performs lazy symbol lookup.
- If the symbol is unavailable, the function returns `UV_ENOSYS`.
- Otherwise it iterates over the buffer in 256-byte slices, calling `getentropy` for each and translating any failure via `UV__ERR(errno)`.

## Dependencies
- Dynamic linker APIs: `dlsym`, `RTLD_DEFAULT`.
- libuv `uv_once` plus error translation helpers.

## Integration Points
- Lets one binary opportunistically use `getentropy()` when the runtime libc exports it, even if compile-time availability was uncertain.
- Fits into libuv's multi-backend entropy selection logic ahead of weaker device-based fallbacks.

## Risks
- Runtime symbol lookup means behavior can vary across deployment environments without recompilation.
- Requests larger than 256 bytes are manually chunked; correctness depends on complete iteration and consistent error propagation.
- There is no retry on `EINTR`; the backend trusts `getentropy()` semantics for small reads.

## Test/Build Signals
- The dynamic lookup pattern is a strong signal that portability across older libcs matters more than compile-time feature detection.
- A useful test matrix includes symbol-present and symbol-absent environments plus reads larger than 256 bytes.
- The compact implementation suggests most higher-level validation happens in shared random API tests rather than file-local tests.
