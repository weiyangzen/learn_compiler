# Research: sources/cmake/Utilities/cmlibuv/src/win/fs.c

## Purpose
This file is the Windows implementation of libuv filesystem requests for the vendored `cmlibuv` copy inside CMake. It translates libuv's cross-platform `uv_fs_*` API into Win32 and NT filesystem operations, handles both synchronous and queued execution, and normalizes Windows-specific path, symlink, stat, and error behavior into libuv result conventions.

## Important APIs/data structures
- Public entry points: `uv_fs_open`, `uv_fs_close`, `uv_fs_read`, `uv_fs_write`, `uv_fs_stat`, `uv_fs_lstat`, `uv_fs_fstat`, `uv_fs_readdir`, `uv_fs_copyfile`, `uv_fs_sendfile`, `uv_fs_readlink`, `uv_fs_realpath`, `uv_fs_statfs`, and related `uv_fs_*` wrappers near the end of the file.
- Worker lifecycle helpers: `uv__fs_work`, `uv__fs_done`, `uv_fs_req_cleanup`.
- Request setup macros: `INIT`, `POST`, `SET_REQ_RESULT`, `SET_REQ_WIN32_ERROR`, `SET_REQ_UV_ERROR`, `VERIFY_FD`.
- Request payload: `uv_fs_t` carries `fs_type`, `result`, `sys_errno_`, `file.fd`, `file.pathw`, `fs.info.*`, `fs.time.*`, `ptr`, and cleanup flags.
- Cleanup flags: `UV_FS_FREE_PATHS`, `UV_FS_FREE_PTR`, `UV_FS_CLEANEDUP`.
- Path/symlink helpers: `fs__capture_path`, `fs__readlink_handle`, `fs__realpath_handle`, `fs__stat_prepare_path`.
- Stat conversion helpers: `uv__filetime_to_timespec`, `fs__stat_handle`, `fs__fstat_handle`, `fs__stat_assign_statbuf`.
- Windows-specific constants and state: long-path/junction prefixes, file disposition flags, `uv__allocation_granularity`, `uv__file_symlink_usermode_flag`.

## Control flow
- `uv__fs_init` runs Windows-side initialization once for allocation granularity and the fd hash used by file descriptor tracking.
- Each public `uv_fs_*` function initializes a `uv_fs_t`, captures UTF-16 paths or scalar arguments into request-owned storage, and then uses `POST`.
- `POST` chooses between immediate execution and background execution. Async requests register with the loop and submit `uv__fs_work` to `uv__work_submit`; sync requests call `uv__fs_work` inline and return `req->result`.
- `uv__fs_work` is the central dispatcher. It switches on `req->fs_type` and invokes the corresponding `fs__*` implementation.
- Individual `fs__*` functions perform Win32/NT operations, translate OS errors into libuv status, and populate `req->result`, `req->ptr`, or request-owned buffers.
- `uv__fs_done` unregisters async work, converts cancellation into `UV_ECANCELED`, and invokes the caller callback.
- `uv_fs_req_cleanup` frees request-owned path buffers, dynamically allocated payloads such as scandir/readdir data, and any heap-allocated iovec storage.

## Dependencies
- Internal libuv headers: `internal.h`, `req-inl.h`, `handle-inl.h`, `fs-fd-hash-inl.h`.
- Public libuv API declarations from `uv.h`.
- Windows APIs and NT helpers via `uv.h`, `winioctl.h`, and symbols declared behind `internal.h`.
- CRT and POSIX-ish compatibility headers such as `direct.h`, `io.h`, `sys/stat.h`, and `sys/utime.h`.
- UTF conversion utilities such as `uv_wtf8_length_as_utf16`, `uv_wtf8_to_utf16`, and `uv_utf16_to_wtf8`.

## Integration points
- The file is the Windows backend behind all high-level `uv_fs_*` calls used elsewhere in libuv/CMake.
- Async execution depends on the loop work queue through `uv__req_register`, `uv__work_submit`, and `uv__req_unregister`.
- File descriptor validation and metadata depend on the fd hash initialized by `uv__fd_hash_init`.
- Symlink and stat behavior feeds into higher-level features that depend on correct `uv_stat_t`, `uv_dir_t`, and path resolution semantics.
- Cleanup behavior is part of the caller contract: code that uses `uv_fs_t` must eventually call `uv_fs_req_cleanup` when the request owns buffers.

## Risks
- The file is large and multiplexes many unrelated operations, so behavioral regressions can easily leak across APIs through shared macros, shared request fields, or cleanup flags.
- Windows path handling is subtle: UTF-8 to UTF-16 conversion, long-path prefixes, junction normalization, UNC handling, and Linux-style reparse points all have special-case logic.
- Sync and async code paths share implementations but have different lifecycle semantics; missed cleanup or cancellation handling can produce leaks or use-after-callback bugs.
- Several operations expose Windows capability gaps or emulation behavior, especially around chmod/chown, symlink support, and stat/lstat differences.
- `req->ptr` is polymorphic across operations, so mismatched cleanup behavior is an easy source of memory management bugs.

## Test/build signals
- This file exports the complete Windows `uv_fs_*` surface, so successful Windows builds require these symbols and their shared helpers to compile together.
- The explicit worker split (`uv__fs_work`/`uv__fs_done`) shows that async filesystem tests should exercise both callback and synchronous forms of the same APIs.
- Presence of dedicated implementations for `scandir`, `opendir`/`readdir`, `copyfile`, `sendfile`, `readlink`, `realpath`, and `statfs` signals that Windows-specific tests likely need coverage for each family rather than only open/read/write.
- The cleanup routine is a concrete validation target: any test that allocates path/result state should ensure `uv_fs_req_cleanup` is safe after success, error, and cancellation.
