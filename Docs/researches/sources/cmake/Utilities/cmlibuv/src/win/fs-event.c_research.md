# Research: sources/cmake/Utilities/cmlibuv/src/win/fs-event.c

## Purpose
Implements Windows filesystem watch support for `uv_fs_event_t` using `ReadDirectoryChangesW` with overlapped I/O on the event loop’s IOCP, including file-vs-directory path handling, UTF-16/UTF-8 conversion, rename/change classification, and close/endgame coordination.

## Important APIs/data structures
- Setup/teardown: `uv_fs_event_init`, `uv_fs_event_start`, `uv_fs_event_stop`, `uv__fs_event_close`, `uv__fs_event_endgame`.
- Completion handling: `uv__process_fs_event_req`, `uv__fs_event_queue_readdirchanges`.
- Path helpers: `uv__split_path`, `uv__relative_path`, `file_info_cmp`.
- Important fields on `uv_fs_event_t`: `dir_handle`, `buffer`, `req_pending`, `filew`, `short_filew`, `dirw`, `path`, embedded `req`, and callback `cb`.
- Global constant: `uv_directory_watcher_buffer_size = 4096`.

## Control flow
`uv_fs_event_init` sets baseline handle state and prepares the embedded request. `uv_fs_event_start` rejects already-active handles, stores the UTF-8 path copy, converts it to UTF-16, opens the target with `CreateFileW`, and determines whether the path is a directory. For file watches it converts to a short path when possible, splits both long and short file names out of the path, then reopens the containing directory because `ReadDirectoryChangesW` watches directories only. It associates the resulting directory handle with the loop’s IOCP, allocates the watch buffer, starts the initial overlapped `ReadDirectoryChangesW`, and marks `req_pending`.

When the IOCP completion arrives, `uv__process_fs_event_req` clears `req_pending` and first checks whether the handle is still active or closing. On successful completions with data, it walks the packed `FILE_NOTIFY_INFORMATION` records in the buffer. Directory watches report every event, while file watches filter against the tracked long or 8.3 short filename. For directory watches it attempts to expand the filename back to the long form when the object still exists. It then converts the chosen UTF-16 name to UTF-8 and maps file actions into libuv’s `UV_RENAME` or `UV_CHANGE` events. Error completions either synthesize a rename event for deleted watched directories or forward a translated libuv error.

After processing, the function either schedules endgame if closing or requeues another `ReadDirectoryChangesW` request if the watch remains active. `uv_fs_event_stop` closes the directory handle, clears active state, and frees cached path fragments; final buffer release waits for `uv__fs_event_endgame` once no overlapped request is pending.

## Dependencies
- Internal headers: `uv.h`, `internal.h`, `handle-inl.h`, `req-inl.h`.
- Windows APIs: `CreateFileW`, `ReadDirectoryChangesW`, `CreateIoCompletionPort`, `GetFileInformationByHandle`, `GetFileInformationByHandleEx`, `GetShortPathNameW`, `GetLongPathNameW`, `GetCurrentDirectoryW`, `CloseHandle`.
- Internal helpers: UTF conversion routines, `uv__malloc`, `uv__free`, `uv__insert_pending_req`, `uv__want_endgame`, `uv_translate_sys_error`, `uv_fatal_error`.

## Integration points
- Completes through the Windows core loop in `win/core.c`, which dispatches `UV_FS_EVENT_REQ` completions to `uv__process_fs_event_req`.
- Uses generic handle close/endgame logic and request initialization macros shared across the backend.
- Exposes watched path strings later through `uv_fs_event_getpath` in `uv-common.c`.

## Risks
- File watches are implemented by watching the parent directory and filtering filenames, so unrelated directory churn can still drive overhead.
- Filename normalization is lossy around deleted/renamed entries: the code may fall back to the 8.3 short name or the raw notification name if long-name resolution fails.
- Overlapped I/O close timing is delicate; `req_pending` must stay in sync to avoid freeing buffers before completion delivery.
- Buffer size is fixed at 4096 bytes, so bursty directory changes can coalesce or overflow into generic change notifications rather than precise per-entry reporting.

## Test/build signals
- Behavior depends heavily on NT path semantics, short-path availability, and whether the watched target is a file or directory; tests should cover both.
- Error-path logic for deleted watched directories and access-denied completions is Windows-specific and worth dedicated coverage.
- Assertions around request state and path matching provide useful debug-time validation of watch lifecycle invariants.
