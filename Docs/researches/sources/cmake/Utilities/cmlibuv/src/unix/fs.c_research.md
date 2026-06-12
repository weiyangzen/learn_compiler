# Research: sources/cmake/Utilities/cmlibuv/src/unix/fs.c

## Purpose
Implements the Unix `uv_fs_*` surface for libuv inside CMake's vendored `cmlibuv`. The file is the central dispatcher for filesystem requests, translating high-level `uv_fs_t` operations into synchronous syscalls, threadpool work items, and on Linux selected `io_uring` fast paths.

## Important APIs/data structures
- Public entry points: `uv_fs_access`, `uv_fs_open`, `uv_fs_read`, `uv_fs_write`, `uv_fs_stat`, `uv_fs_scandir`, `uv_fs_sendfile`, `uv_fs_copyfile`, `uv_fs_req_cleanup`, `uv_fs_get_system_error`.
- Core worker/completion helpers: `uv__fs_work`, `uv__fs_done`, `uv__fs_post`.
- Per-operation helpers: `uv__fs_open`, `uv__fs_read`, `uv__fs_write_all`, `uv__fs_sendfile`, `uv__fs_copyfile`, `uv__fs_statfs`, `uv__fs_realpath`, `uv__fs_readlink`, `uv__to_stat`.
- Request state lives in `uv_fs_t`: `fs_type`, `result`, `ptr`, `path`, `new_path`, `bufs`, `nbufs`, `off`, `file`, `statbuf`, `work_req`, `cb`.
- Macro layer `INIT`, `PATH`, `PATH2`, `POST` standardizes request initialization, argument capture, and async submission.

## Control flow
- Public `uv_fs_*` functions populate `uv_fs_t`, copy arguments when a callback is supplied, and either:
  - submit async work with `uv__work_submit`, or
  - execute synchronously by calling `uv__fs_work` inline.
- Linux async calls opportunistically divert into `uv__iou_fs_*` helpers before the generic threadpool path. If the `io_uring` helper accepts the request, completion skips `uv__fs_work` and arrives later through the loop backend.
- `uv__fs_work` switches on `req->fs_type`, performs the syscall/helper, retries on `EINTR` for most operations except close/read, and stores either a libuv negative error or a positive result in `req->result`.
- Stat-family success paths also expose `req->ptr = &req->statbuf` so callers consume normalized metadata.
- `uv__fs_done` unregisters the async request, converts cancellation into `UV_ECANCELED`, then invokes the user callback.
- `uv_fs_req_cleanup` releases any path copies, dynamically allocated buffer arrays, scandir/readdir state, and heap-backed result payloads.

## Dependencies
- Internal libuv services from `internal.h`: request registration, threadpool submission, platform helpers, `uv__malloc`/`uv__free`, stat conversion support, Linux `io_uring` hooks.
- OS interfaces: `open`, `read`, `write`, `preadv`, `pwritev`, `rename`, `mkdir`, `readlink`, `realpath`, `sendfile`, `statfs/statvfs`, `fdatasync/fsync`, `copy_file_range`/`FICLONE`-style cloning, per-platform timestamp syscalls.
- Heavy conditional compilation for Apple, Linux, SunOS, AIX, MVS, NetBSD, QNX, Haiku, and bootstrap builds.

## Integration points
- Called by the public libuv API layer and by consumers such as process, pipe, and higher-level runtime bindings that need portable file I/O.
- Async work integrates with the generic loop work queue through `uv__work_submit`.
- On Linux, request entry points cooperate with `unix/linux.c` `io_uring` support via `uv__iou_fs_*`.
- Uses `internal.h` time/stat abstractions so platform backends normalize `struct stat` into `uv_stat_t`.

## Risks
- The file mixes direct `-1/errno` syscall conventions with libuv-style negative error codes; correctness depends on `uv__fs_work` being the sole translation point.
- Memory ownership varies between sync and async calls. Cleanup bugs here would leak or free user-owned pointers.
- Platform branches are numerous and easy to regress, especially timestamp handling, copyfile cloning semantics, and `sendfile` fallbacks.
- Partial-write logic in `uv__fs_write_all` and mixed sync/async buffer handling are sensitive to offset updates and buffer lifetime.
- Linux `io_uring` fallback behavior must stay aligned with the completion path in `linux.c`; otherwise requests can complete twice or leak request registration.

## Test/build signals
- Build signals: extensive `#if` gating indicates this file is compiled across many Unix targets and bootstrap configurations.
- Behavioral signals to verify: async and sync parity for all `uv_fs_*` calls, cleanup after canceled requests, stat normalization, partial write handling, clone/copy fallback behavior, and Linux `io_uring` vs threadpool equivalence.
- Regression-prone areas likely need platform-specific coverage: `futime/utime/lutime`, `sendfile`, `copyfile`, `statfs`, `realpath`, and directory iteration APIs.
