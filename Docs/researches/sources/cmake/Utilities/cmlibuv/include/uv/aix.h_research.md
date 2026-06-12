# Research: sources/cmake/Utilities/cmlibuv/include/uv/aix.h

## Purpose
`uv/aix.h` injects AIX-specific private fields into libuv's public loop and filesystem-event handle layouts.

## Important APIs/Data Structures
- Defines `UV_PLATFORM_LOOP_FIELDS` with `int fs_fd`.
- Defines `UV_PLATFORM_FS_EVENT_FIELDS` with an `uv__io_t event_watcher` and `char *dir_filename`.

## Control Flow
- There is no runtime control flow here; the header participates through macro expansion when `uv/unix.h` includes it on AIX builds.
- The added fields let Unix backend code store AIX-specific filesystem event watcher state inside generic `uv_loop_t` and `uv_fs_event_t` layouts.

## Dependencies
- Assumes `uv__io_t` is already declared by `uv/unix.h`.

## Integration Points
- Included from `uv/unix.h` when `_AIX` is active and not overridden by IBM i handling.
- Backend sources selected in the CMake build, especially `src/unix/aix.c` and `src/unix/aix-common.c`, rely on these fields existing.

## Risks
- Any divergence between these macro-defined fields and the AIX backend source expectations becomes an ABI/layout bug.
- The file is intentionally minimal, so most semantics live elsewhere and are easy to forget during maintenance.

## Test/Build Signals
- The main signal is successful AIX compilation and correct fs event behavior.
- Because the file alters struct layout, size and offset compatibility matter for platform tests.
