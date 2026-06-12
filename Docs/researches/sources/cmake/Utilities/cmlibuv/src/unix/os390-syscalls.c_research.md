# Research: sources/cmake/Utilities/cmlibuv/src/unix/os390-syscalls.c

## Purpose
Implements z/OS syscall and libc compatibility shims for libuv, centered on an epoll-like abstraction backed by `poll()` plus a process-affined message queue.

## Important APIs/Data Structures
- Epoll emulation APIs: `epoll_create1`, `epoll_ctl`, `epoll_wait`, `epoll_file_close`, `epoll_queue_close`.
- Utility shims: `scandir`, `mkdtemp`, `os390_readlink`, `uv__os390_cleanup`.
- Global state includes `global_epoll_queue`, `global_epoll_lock`, and a `uv_once_t` used to install fork handlers and initialize shared structures.
- `uv__os390_epoll` stores a sparse `pollfd` array where the last slot is reserved for the message queue.

## Control Flow
- One-time initialization sets up the global queue, lock, and `pthread_atfork` hooks; child fork handling resets the once-state and clears inherited epoll storage without touching parent-owned queues.
- `epoll_create1()` allocates a backend, creates a private message queue, reserves the final `pollfd` entry for that queue, and registers the instance globally.
- `epoll_ctl()` mutates the sparse `pollfd` array under a global mutex, resizing to at least `fd + 2` so the last slot remains available for message delivery.
- `epoll_wait()` calls `poll()` using z/OS mixed fd/message queue counting macros, then copies ready file descriptors and optionally one message-queue pseudo-event into the caller's event array.
- `epoll_file_close()` walks all live backends and invalidates a closed fd to avoid stale interest.

## Dependencies
- z/OS message queues: `msgget`, `msgsnd`, `msgrcv`, `msgctl`.
- POSIX `poll`, directory APIs, `pthread_atfork`, and libuv queue/allocation primitives.
- z/OS path semantics for `os390_readlink()` and filesystem behavior for `mkdtemp()`.

## Integration Points
- `os390.c` treats this file as the platform backend implementing the event loop's epoll contract.
- Filesystem notifications on z/OS rely on the reserved message queue slot so file-change messages can be surfaced through the same polling pipeline as ordinary fds.
- `epoll_file_close()` is a cross-cutting hook that keeps backend state coherent when unrelated code closes descriptors.

## Risks
- Sparse arrays indexed by raw fd can grow large if high-numbered descriptors appear, increasing memory use.
- The global lock serializes all epoll backend mutation, which may limit concurrency and creates strict fork-order requirements.
- Semaphore wrappers are declared here but implemented as `UNREACHABLE()`, so any accidental caller into these shims would crash.

## Test/Build Signals
- Strong z/OS build signals include `zos-base.h`, `sys/msg.h`, and the custom `_SET_FDS_MSGS` poll accounting.
- Comments around fork handling and reserved message-queue position show this is compensating for real z/OS kernel model differences.
- Validation should include add/mod/del cycles, message queue readiness, fd close invalidation, and post-fork loop recreation.
