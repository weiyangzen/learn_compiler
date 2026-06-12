# Research: sources/cmake/Utilities/cmlibuv/include/uv/sunos.h

## Purpose
`uv/sunos.h` contributes Solaris-specific loop and optional fs-event fields for libuv.

## Important APIs/Data Structures
- Includes `<sys/port.h>` and `<port.h>`.
- `UV_PLATFORM_LOOP_FIELDS` adds `uv__io_t fs_event_watcher` and `int fs_fd`.
- When `PORT_SOURCE_FILE` is defined, `UV_PLATFORM_FS_EVENT_FIELDS` adds `file_obj_t fo` and `int fd`.

## Control Flow
- This file is activated by `uv/unix.h` on SunOS builds.
- The loop always reserves fs-event-related state so Unix backend code can avoid further `#ifdef` complexity.
- Fs-event handle fields are only present when the platform headers expose file-port support through `PORT_SOURCE_FILE`.

## Dependencies
- Depends on Solaris event port headers and on `uv__io_t` from `uv/unix.h`.

## Integration Points
- Works with `src/unix/sunos.c`, which is selected in the CMake build.
- The conditional fs-event fields mirror Solaris capability detection at compile time.

## Risks
- Conditional struct layout based on `PORT_SOURCE_FILE` can create subtle ABI differences between Solaris environments.
- The header intentionally reserves fs-event watcher state even on builds without file watching, so backend code must handle partially supported configurations carefully.

## Test/Build Signals
- Solaris build coverage should include both environments with and without `PORT_SOURCE_FILE`.
- Event-port and fs-event runtime tests are the strongest correctness signal.
