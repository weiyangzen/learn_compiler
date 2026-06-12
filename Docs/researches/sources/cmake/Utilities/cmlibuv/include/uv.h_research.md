# Research: sources/cmake/Utilities/cmlibuv/include/uv.h

## Purpose
`uv.h` is the primary public libuv header. It defines the exported ABI surface for event loops, handles, requests, networking, filesystem operations, subprocesses, timers, threadpool-backed requests, and error reporting.

## Important APIs/Data Structures
- Defines `UV_EXTERN` visibility/import-export behavior.
- Declares core opaque types such as `uv_loop_t`, `uv_handle_t`, `uv_stream_t`, `uv_tcp_t`, `uv_udp_t`, `uv_pipe_t`, `uv_fs_t`, `uv_work_t`, and many callback typedefs.
- Enumerations include `uv_errno_t`, `uv_handle_type`, `uv_req_type`, `uv_loop_option`, `uv_run_mode`, UDP/TCP flag sets, TTY modes, process stdio flags, and more.
- Struct families are built from macro field blocks: `UV_REQ_FIELDS`, `UV_HANDLE_FIELDS`, `UV_STREAM_FIELDS`, then concrete request/handle structs append family-specific fields.
- High-value APIs include loop lifecycle (`uv_default_loop()`, `uv_loop_init()`, `uv_run()`), stream I/O (`uv_listen()`, `uv_read_start()`, `uv_write()`), transport setup (`uv_tcp_*`, `uv_udp_*`, `uv_pipe_*`), async/timer primitives, DNS helpers, process spawning, filesystem requests, work-queue requests, allocator replacement, and error translation helpers.

## Control Flow
- Preprocessor flow selects `uv/win.h` or `uv/unix.h`, which then inject platform-private fields into the public struct definitions.
- The API is organized around request and handle lifecycles: initialize object, start an operation, drive progress through `uv_run()`, receive completion callbacks, and close/free once inactive.
- Many structs are pseudo-inheritance layouts: concrete types embed the base-field macros first so generic functions can operate on them through base pointers.
- Error handling is normalized through `uv_errno_t`, `uv_translate_sys_error()`, `uv_strerror()`, and `uv_err_name()`.

## Dependencies
- Includes `uv/errno.h`, `uv/version.h`, and either `uv/win.h` or `uv/unix.h`.
- Uses C library headers such as `<stddef.h>`, `<stdio.h>`, `<stdint.h>`, and `<math.h>`.
- Relies on `threadpool.h` and platform-private headers indirectly via `uv/unix.h`.

## Integration Points
- This header is the boundary every consumer of vendored libuv uses.
- The platform headers define hidden storage that must remain layout-compatible with backend sources chosen by `CMakeLists.txt`.
- Request types like `uv_getaddrinfo_t`, `uv_fs_t`, and `uv_work_t` integrate directly with the internal threadpool contract in `uv/threadpool.h`.

## Risks
- Because public structs expose private reserved fields and platform-specific tails, ABI stability depends on careful macro discipline.
- The header is large and feature-rich; vendoring changes or partial source selection can create mismatches between declared APIs and compiled backend support.
- Some comments note deprecated functions and non-2038-proof time structs, signaling future compatibility pressure.

## Test/Build Signals
- `UV_VERSION_*` and the documented ABI policy imply that binary compatibility is a key expectation.
- Cross-platform build coverage is essential because the same public structs get different private field injections on each OS family.
- API-level tests should cover object sizes, callback dispatch, loop behavior, and error naming/translation.
