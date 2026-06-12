# Research: sources/cmake/Utilities/cmlibuv/include/uv/unix.h

## Purpose
`uv/unix.h` is the Unix-side platform bridge for libuv's public ABI. It imports system headers, selects the appropriate per-OS customization header, defines internal Unix watcher/request storage macros, and maps generic libuv types onto POSIX primitives.

## Important APIs/Data Structures
- Includes the major Unix networking, filesystem, terminal, threading, and signal headers, plus `threadpool.h`.
- Selects one of `posix.h`, `linux.h`, `os390.h`, `aix.h`, `sunos.h`, `darwin.h`, or `bsd.h` based on target macros, with a special `CMAKE_BOOTSTRAP` path.
- Declares `uv__io_t`, the internal watcher struct used for backend file-descriptor polling.
- Defines core Unix typedefs like `uv_file`, `uv_os_sock_t`, `uv_pid_t`, `uv_thread_t`, `uv_mutex_t`, `uv_rwlock_t`, `uv_sem_t`, `uv_cond_t`, `uv_key_t`, and `uv_barrier_t`.
- Provides large macro field blocks such as `UV_LOOP_PRIVATE_FIELDS`, `UV_WRITE_PRIVATE_FIELDS`, `UV_STREAM_PRIVATE_FIELDS`, `UV_FS_PRIVATE_FIELDS`, `UV_SIGNAL_PRIVATE_FIELDS`, and many filesystem flag translations (`UV_FS_O_*`).

## Control Flow
- Preprocessor selection is the main control flow: the target platform determines which extra fields get spliced into public structs declared in `uv.h`.
- `CMAKE_BOOTSTRAP` deliberately routes to `posix.h` and simplified threading typedefs so bootstrap builds do not depend on the full platform feature set.
- Runtime semantics are encoded through struct fields: loop queues, async watchers, timer heap, process-handle queues, pending write queues, threadpool request payloads, and signal tree entries all live in these macros.
- Filesystem flag macros normalize system constants into libuv's portable API surface.

## Dependencies
- Depends on the system's POSIX headers, `threadpool.h`, and exactly one OS-specific `uv/*.h` overlay.
- Assumes `uv.h` has already declared common public types such as `uv_async_t`, `uv_signal_t`, and callback typedefs when some macros are expanded.

## Integration Points
- This header is included from `uv.h` on all non-Windows builds and therefore directly shapes the layout of every public libuv Unix handle and request type.
- It is tightly coupled to backend source files under `src/unix/` and to the platform-selection logic in `CMakeLists.txt`.
- Bootstrap mode ties this vendored libuv copy to CMake's own reduced-build environment.

## Risks
- Public ABI on Unix is heavily macro-driven; small edits here can silently alter many struct layouts at once.
- Bootstrap substitutions replace pthread and semaphore types with `int`, which is convenient for bootstrap but easy to misuse if code assumes full pthread semantics.
- The large set of filesystem flag remaps is platform-sensitive and prone to drift as kernels and libc headers evolve.

## Test/Build Signals
- The strongest signals are cross-platform compilation and runtime loop/network/filesystem tests on the Unix families selected here.
- Bootstrap builds deserve explicit coverage because they take a materially different preprocessor path.
- Struct-size and behavior tests for signals, async work, timers, fs requests, and stream I/O all exercise this header indirectly.
