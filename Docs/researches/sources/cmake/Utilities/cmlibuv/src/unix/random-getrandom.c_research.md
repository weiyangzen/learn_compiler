# Research: sources/cmake/Utilities/cmlibuv/src/unix/random-getrandom.c

## Purpose
Implements a `getrandom()`-based entropy backend with direct use on Linux and runtime symbol lookup on non-Linux platforms that may expose a compatible libc wrapper.

## Important APIs/Data Structures
- `uv__random_getrandom()` is the exported backend.
- On non-Linux targets, `uv__random_getrandom_init()` resolves `getrandom` dynamically and can return `UV_ENOSYS`.
- The function pointer type uses `ssize_t (*)(void*, size_t, unsigned)` to match `getrandom` semantics.

## Control Flow
- Initialization is a no-op on Linux and a lazy `dlsym` lookup elsewhere.
- The read loop processes at most 256 bytes per syscall to minimize interruption risk and honor documented small-read guarantees.
- `EINTR` is retried; zero-byte returns become `UV_EIO`; other failures become `UV__ERR(errno)`.

## Dependencies
- Linux or libc `getrandom` API.
- `dlsym` and `uv_once` on non-Linux builds.
- libuv error macros.

## Integration Points
- Likely the preferred Unix entropy backend when available because it avoids filesystem dependency and device initialization.
- Shares the same public-facing random API pipeline as `random-getentropy.c`, `random-devurandom.c`, and `random-sysctl-linux.c`.

## Risks
- Runtime behavior differs by OS branch: Linux assumes the symbol/syscall path exists, while non-Linux may return `UV_ENOSYS`.
- The backend is blocking and synchronous; entropy starvation or kernel-specific behavior is surfaced directly.
- Small-chunk looping helps against `EINTR` starvation but can still make large reads relatively syscall-heavy.

## Test/Build Signals
- The explicit `__linux__` fast path is a build signal that Linux is the primary target for this backend.
- Useful validation includes interrupted syscalls, zero-byte failure handling, and environment checks where `getrandom` is missing at runtime.
- No embedded tests exist; the file is designed to be exercised through higher-level random API coverage.
