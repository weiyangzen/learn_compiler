# Research: sources/cmake/Utilities/cmcurl/lib/curlx/wait.c

## Purpose
Provides a portable millisecond sleep helper used when libcurl needs to wait without an actual socket set, especially as a fallback inside polling code paths.

## Important APIs/data structures
- `curlx_wait_ms(timediff_t timeout_ms)`: waits up to the requested timeout and returns `0` on elapsed/interrupted wait or `-1` on invalid/system error.

## Control flow
- Returns immediately for `0`.
- Rejects negative timeouts by setting socket errno to `SOCKEINVAL`.
- Uses `delay()` on MSDOS, `Sleep()` on Windows, and `select(0, ...)` with a converted `timeval` elsewhere.
- Treats `EINTR` from `select()` as non-fatal and normalizes it to `0`.
- Clamps very large Windows timeouts to avoid `ULONG_MAX == INFINITE`.

## Dependencies
- `curlx/timediff.h` for `timediff_t` and `curlx_mstotv`.
- Platform socket/error macros via `curl_setup.h`.
- `select()` availability is mandatory; the file hard-errors if `HAVE_SELECT` is not defined.

## Integration points
- Used by higher-level polling/transfer loops when there are no descriptors to block on.
- Referenced from [`easy.c`](sources/cmake/Utilities/cmcurl/lib/easy.c) debug event-transfer path.

## Risks
- `select(0, ...)` behavior is platform-sensitive; the file explicitly avoids `poll()` for this case on Apple systems.
- It is not suitable for indefinite waits and intentionally treats negative values as invalid input.

## Test/build signals
- Compile-time split across MSDOS, `_WIN32`, and generic POSIX-like platforms.
- The explicit `#error` on missing `select()` support is a strong build signal that this helper is a required portability layer.
