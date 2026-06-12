# Research: sources/cmake/Utilities/cmlibuv/src/unix/internal.h

## Purpose
Defines the Unix-internal contract shared by the `cmlibuv` source files: portability macros, feature flags, internal prototypes, lightweight inline helpers, and platform capability switches.

## Important APIs/data structures
- Core macros: `ACCESS_ONCE`, `ROUND_UP`, `UNREACHABLE`, `SAVE_ERRNO`, `UV_UNUSED`, `UV__PATH_MAX`, `UV__POLLRDHUP`, `UV__POLLPRI`.
- Internal enums:
  - loop flags `UV_LOOP_BLOCK_SIGPROF`, `UV_LOOP_REAP_CHILDREN`, `UV_LOOP_ENABLE_IO_URING_SQPOLL`.
  - interface exclusion flags.
  - `uv_clocktype_t`.
  - `uv__io_cb_t` callback discriminator for watcher dispatch.
- Data structures:
  - `union uv__sockaddr`.
  - `uv__stream_queued_fds_t`.
  - Linux-only `uv__statx_timestamp` and `uv__statx`.
- Inline/static helpers: `uv__update_time`, `uv__basename_r`, `uv__fstat`, `uv__lstat`, `uv__stat`.
- Large prototype surface for core I/O, loop, stream, signal, random, process-title, fs-event, and Linux `io_uring` helpers.

## Control flow
- This header does not implement runtime control flow directly, but it determines dispatch behavior through:
  - `uv__io_cb_get` / `uv__io_cb_set`, which encode watcher callback kinds in `uv__io_t`.
  - compile-time fallback macros that replace unsupported platform hooks with `UNREACHABLE()` or zero-return stubs.
  - Linux-only `io_uring` function declarations that become macro no-ops on other platforms.
- `uv__update_time` is the main inline timing path used by loop initialization and polling code to refresh `loop->time` from `uv__hrtime(UV_CLOCK_FAST)`.

## Dependencies
- Pulls in `uv-common.h` and a broad set of system headers conditioned by platform.
- Binds together platform-specific sources such as `linux.c`, `kqueue.c`, `fsevents.c`, AIX/AHAFS hooks, and Darwin-specific syscalls.
- Includes sanitizer integration for MemorySanitizer and ThreadSanitizer detection.

## Integration points
- Included by nearly every Unix implementation file in this subset, making it the main internal ABI boundary across loop, fs, DNS, and platform backends.
- Encodes which platforms provide fs-event backends, `io_uring`, `kqueue EVFILT_USER`, CPU affinity, and bootstrap substitutions for pthread APIs.
- Exported inline stat wrappers and path helpers are directly consumed by files like `kqueue.c`, `linux.c`, and `fs.c`.

## Risks
- Because the header centralizes portability policy, an incorrect macro or prototype here can break many files at once.
- Stub macros that expand to `UNREACHABLE()` assume call sites are fully platform-gated; mismatches become runtime aborts.
- `io_uring` declarations and no-op replacements must stay consistent with the request entry points in `fs.c` and completion logic in `linux.c`.
- The header mixes public-ish prototypes with inline code and platform feature tests, so subtle include-order or macro-definition changes can alter behavior unexpectedly.

## Test/build signals
- Build signals: dense conditional compilation indicates this header is a major portability choke point.
- Good validation includes cross-platform compile coverage, bootstrap build coverage, sanitizer builds, and event-loop/file-I/O smoke tests that exercise the declared backends selected by these macros.
