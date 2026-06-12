# Research: sources/cmake/Utilities/cmlibuv/include/uv/posix.h

## Purpose
`uv/posix.h` injects generic poll-based loop storage for Unix-like platforms that do not have a more specialized libuv header.

## Important APIs/Data Structures
- `UV_PLATFORM_LOOP_FIELDS` adds a dynamically managed `struct pollfd* poll_fds` array, usage/size counters, and a `poll_fds_iterating` flag.

## Control Flow
- The header is compile-time only.
- The injected fields support backends that use `poll()`/`ppoll()` style iteration rather than `epoll`, `kqueue`, `inotify`, or platform-specific fs-event integrations.

## Dependencies
- Assumes `struct pollfd` is visible from the including compilation context.

## Integration Points
- Included by `uv/unix.h` for bootstrap builds and for platforms such as IBM i, HP-UX, Cygwin/MSYS, Haiku, QNX, and GNU/Hurd.
- Backend sources like `src/unix/posix-poll.c` rely on these fields.

## Risks
- The presence of an iteration flag suggests reentrancy-sensitive array mutation; backend code must coordinate updates carefully.
- Since only loop fields are defined here, fs-event support may be absent or provided elsewhere depending on the target platform.

## Test/Build Signals
- Poll-array growth, iteration, and teardown behavior should be covered on the platforms that use this header.
- Bootstrap builds are especially relevant because `uv/unix.h` routes them here explicitly.
