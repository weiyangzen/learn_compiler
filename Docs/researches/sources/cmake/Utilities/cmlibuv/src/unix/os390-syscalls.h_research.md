# Research: sources/cmake/Utilities/cmlibuv/src/unix/os390-syscalls.h

## Purpose
Declares the z/OS compatibility layer that fills in missing Unix interfaces for libuv, most notably an epoll-shaped API built on top of z/OS primitives.

## Important APIs/Data Structures
- Defines `struct epoll_event` with `events`, `fd`, and `is_msg`, matching the needs of the local emulation rather than Linux's exact ABI.
- Defines `uv__os390_epoll`, which stores a queue link, a dynamically sized `pollfd` array, size metadata, and a message queue descriptor.
- Declares epoll-like functions `epoll_create1()`, `epoll_ctl()`, `epoll_wait()`, `epoll_file_close()`, and utility shims such as `mkdtemp`, `os390_readlink`, `scandir`, and semaphore wrappers.

## Control Flow
- This header itself has no runtime flow; its main role is to standardize the interface shared by `os390-syscalls.c` and the higher-level z/OS platform file `os390.c`.
- The shape of `uv__os390_epoll` reveals that the backend multiplexes ordinary fds and a dedicated message queue entry inside one poll array.

## Dependencies
- Pulls in `uv.h`, `internal.h`, `dirent.h`, `poll.h`, `pthread.h`, and `zos-base.h`.
- Exposes z/OS-specific constants such as `UV__O_CLOEXEC` and epoll op values expected by the local implementation.

## Integration Points
- Included by `os390-syscalls.c` for implementation and by `os390.c` for event-loop integration.
- Acts as the contract boundary between shared libuv code that expects epoll-like behavior and z/OS code that cannot provide Linux syscalls directly.

## Risks
- The declared `struct epoll_event` is intentionally non-Linux, so code must stay within this local compatibility boundary.
- Semaphore declarations map to z/OS-specific typedefs (`UV_PLATFORM_SEM_T`) and are only safe if all callers follow the platform split correctly.
- Constants such as `MAX_EPOLL_INSTANCES` and `MAX_ITEMS_PER_EPOLL` suggest design expectations, but the implementation does not appear to enforce all of them uniformly.

## Test/Build Signals
- Build signal is strong: this header only compiles in the z/OS branch because of `zos-base.h` and custom semaphore types.
- The API surface mirrors exactly what `os390.c` needs, which is a good indication the abstraction was made to isolate platform gaps rather than expose general-purpose helpers.
- Validation depends on successful compilation of both `os390-syscalls.c` and `os390.c` and on runtime exercise of file I/O polling plus filesystem notifications.
