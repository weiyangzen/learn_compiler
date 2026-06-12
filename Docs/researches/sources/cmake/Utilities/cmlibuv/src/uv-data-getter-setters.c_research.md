# Research: sources/cmake/Utilities/cmlibuv/src/uv-data-getter-setters.c

## Purpose
Implements small public accessor helpers for libuv handles, requests, loops, UDP queues, processes, and filesystem requests so embedders can inspect opaque structs without reaching into internal fields directly.

## Important APIs/data structures
- Type/name accessors: `uv_handle_type_name`, `uv_handle_get_type`, `uv_req_type_name`, `uv_req_get_type`.
- User-data accessors: `uv_handle_get_data`, `uv_handle_set_data`, `uv_req_get_data`, `uv_req_set_data`, `uv_loop_get_data`, `uv_loop_set_data`.
- Queue/metadata accessors: `uv_stream_get_write_queue_size`, `uv_udp_get_send_queue_size`, `uv_udp_get_send_queue_count`, `uv_process_get_pid`.
- FS request accessors: `uv_fs_get_type`, `uv_fs_get_result`, `uv_fs_get_ptr`, `uv_fs_get_path`, `uv_fs_get_statbuf`.

## Control flow
Each function is a direct field read or write with no additional allocation, locking, or validation. The type-name helpers switch over `UV_HANDLE_TYPE_MAP` or `UV_REQ_TYPE_MAP` and return lowercase string literals for recognized enum values, otherwise `NULL`. All other functions simply expose already-populated fields from the underlying public structs.

## Dependencies
- Only includes `uv.h`.
- Relies on public libuv struct layouts for `uv_handle_t`, `uv_req_t`, `uv_stream_t`, `uv_udp_t`, `uv_process_t`, `uv_fs_t`, and `uv_loop_t`.

## Integration points
- Complements the opaque-public-struct API design by providing safe read/write accessors for embedders and language bindings.
- Queue size accessors reflect counters maintained by backend implementations such as `unix/udp.c`.
- FS accessors expose results populated by platform-specific filesystem backends.

## Risks
- There is no null-checking; callers must pass valid pointers.
- Returned pointers such as `req->ptr`, `req->path`, and `req->statbuf` reflect backend-owned lifetime rules, so consumers can easily hold stale references after cleanup.
- Type-name helpers intentionally return `NULL` for unknown/private enum values; code that assumes non-null names may fail on future expansions.

## Test/build signals
- The file is simple enough that ABI compatibility matters more than algorithmic testing; breakage typically shows up in bindings or downstream consumers.
- Since it reads fields maintained elsewhere, effective validation depends on integration tests that exercise those producers, not unit tests of this file in isolation.
