# Research: sources/cmake/Utilities/cmlibuv/include/uv/bsd.h

## Purpose
`uv/bsd.h` contributes BSD-family private fields and capability flags to libuv's Unix ABI layer.

## Important APIs/Data Structures
- Defines `UV_PLATFORM_FS_EVENT_FIELDS` with an `uv__io_t event_watcher`.
- Defines `UV_IO_PRIVATE_PLATFORM_FIELDS` with `int rcount` and `int wcount`.
- Defines `UV_HAVE_KQUEUE 1`.

## Control Flow
- The header is consumed through macro expansion by `uv/unix.h`.
- `UV_HAVE_KQUEUE` acts as a compile-time feature flag for BSD backends that use `kqueue`.
- The I/O private fields give backend code per-watcher read/write registration counters.

## Dependencies
- Depends on `uv__io_t` being declared in `uv/unix.h`.

## Integration Points
- Included for FreeBSD, NetBSD, OpenBSD, and DragonFlyBSD in `uv/unix.h`.
- Works with backend sources such as `src/unix/kqueue.c` and BSD-specific event code selected by the CMake build.

## Risks
- The `kqueue` capability macro must stay synchronized with backend source assumptions.
- Layout changes in `uv__io_t` or fs event handles would break BSD backends if these fields move unexpectedly.

## Test/Build Signals
- Compilation against BSD targets and functional event-loop/fs-event tests are the main signals.
- Since `rcount` and `wcount` are private state, watcher registration and deregistration paths deserve coverage.
