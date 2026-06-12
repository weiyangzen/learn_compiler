# Research: sources/cmake/Utilities/cmlibuv/src/uv-common.h

## Purpose
Defines the private, cross-platform glue layer for libuv internals: shared macros, handle and request state flags, allocator prototypes, loop-metrics structures, helper macros for lifecycle bookkeeping, and backend hook declarations used by common and platform-specific source files.

## Important APIs/data structures
- Error and utility macros: `UV__ERR`, `ARRAY_SIZE`, `ARRAY_END`, `container_of`, `STATIC_ASSERT`, `uv__exchange_int_relaxed`, `UV__UDP_DGRAM_MAXSIZE`.
- Handle flag enum: common bits such as `UV_HANDLE_CLOSING`, `UV_HANDLE_ACTIVE`, `UV_HANDLE_REF`, plus type-specific overlays for streams, UDP, TTY, signals, pipes, polls, and processes.
- Handle/request bookkeeping macros: `uv__req_register`, `uv__req_unregister`, `uv__handle_start`, `uv__handle_stop`, `uv__handle_ref`, `uv__handle_unref`, `uv__handle_init`, `UV_REQ_INIT`, `uv__req_init`.
- Backend hook declarations: `uv__loop_configure`, `uv__loop_close`, `uv__read_start`, `uv__tcp_bind`, `uv__tcp_connect`, `uv__udp_*`, `uv__socket_sockopt`, timer cleanup, work queue submission, and fs cleanup helpers.
- Metrics/internal state structs: `uv__loop_metrics_s`, `uv__loop_internal_fields_s`, and Linux-only `uv__iou`.

## Control flow
This header does not execute runtime logic directly, but it defines the control primitives that most libuv source files rely on. The handle macros govern active-handle accounting and reference counts on every backend. `uv__handle_init` inserts a handle into the loop queue and sets the initial `UV_HANDLE_REF` state, while `uv__handle_start/stop` mutate `loop->active_handles` only when the handle is ref-counted. Request macros similarly centralize active request counting.

The header also controls how internal loop data is accessed. `uv__get_internal_fields` and `uv__get_loop_metrics` abstract the opaque `loop->internal_fields` payload, allowing common metrics code and backend event loops to share one layout contract. Backend source files depend on the declared hook set to implement platform-specific behavior behind stable internal signatures.

## Dependencies
- Includes `uv.h`, `uv/tree.h`, `queue.h`, and `strscpy.h`.
- Uses C11 atomics where available and falls back to Windows interlocked primitives.
- Assumes public libuv type definitions such as `uv_loop_t`, `uv_handle_t`, `uv_udp_t`, `uv_metrics_t`, and `uv__work`.

## Integration points
- Included by both common code (`uv-common.c`) and backend internals (`unix/*.c`, `win/*.c`), making it the principal internal ABI contract for this cmlibuv subset.
- Its flag values are consumed throughout TTY, UDP, async, fs-event, and core-loop files.
- The allocator and metrics prototypes are implemented in `uv-common.c`; event-loop and transport declarations are implemented in backend files like `win/core.c` and `unix/udp.c`.

## Risks
- Several flag constants intentionally reuse the same bit positions for different handle subtypes. That is safe only because each handle interprets its own type-specific range correctly; accidental cross-type assumptions would be subtle and dangerous.
- Lifecycle macros update counts conditionally based on current flags. Bypassing them in backend code would corrupt loop liveness accounting.
- `uv__loop_internal_fields_s` contains Linux-only members behind `#ifdef __linux__`; any layout drift between declaration and backend expectations would break metrics or io_uring support.

## Test/build signals
- The header is saturated with platform conditionals (`_WIN32`, `__linux__`, `_MSC_VER`), so successful compilation across target toolchains is itself an important signal.
- Assertions embedded in macros such as `uv__req_unregister` mean debug builds can detect bookkeeping bugs that release builds will otherwise silently tolerate.
- Since this is a private header, downstream build breaks usually indicate internal API drift rather than user-code misuse.
