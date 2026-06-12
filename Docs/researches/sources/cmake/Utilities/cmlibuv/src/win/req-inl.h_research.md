# Research: sources/cmake/Utilities/cmlibuv/src/win/req-inl.h

## Purpose
This header defines the core Windows request-status macros used by overlapped I/O code in libuv. It standardizes how request success, NTSTATUS values, socket errors, active-handle accounting, and synthetic completion posting are represented across the Windows backend.

## Important APIs/data structures
- `SET_REQ_STATUS`, `SET_REQ_SUCCESS`, `SET_REQ_ERROR`, `GET_REQ_STATUS`: encode/decode request completion state in `req->u.io.overlapped.Internal`.
- `REQ_SUCCESS`, `GET_REQ_ERROR`, `GET_REQ_SOCK_ERROR`: convert the stored completion status into Windows or Winsock error space.
- `REGISTER_HANDLE_REQ` and `UNREGISTER_HANDLE_REQ`: couple a handle’s active-count tracking with loop request registration.
- `UV_SUCCEEDED_WITHOUT_IOCP` and `UV_SUCCEEDED_WITH_IOCP`: macros used by transport code to distinguish immediate completion, queued completion, and synchronous-bypass behavior.
- `POST_COMPLETION_FOR_REQ`: pushes an overlapped structure into the loop IOCP with `PostQueuedCompletionStatus`.

## Control flow
- This file does not execute logic directly; instead, transport and process backends include it and use the macros at request creation, immediate-completion fallback, and completion-dispatch time.
- A typical path is: zero/fill overlapped state, submit Win32/Winsock I/O, mark request success/error through these macros if needed, register the handle request, and either rely on the kernel IOCP path or synthesize completion with `POST_COMPLETION_FOR_REQ`.

## Dependencies
- Requires `uv.h`, `internal.h`, and the libuv `uv_req_t`/`uv_loop_t` layouts.
- Relies on `pRtlNtStatusToDosError`, `uv__ntstatus_to_winsock_error`, `uv__req_register`, `uv__req_unregister`, `INCREASE_ACTIVE_COUNT`, and `DECREASE_ACTIVE_COUNT` from the broader Windows/internal runtime.
- Uses NTSTATUS macros such as `NT_SUCCESS` and `STATUS_SUCCESS`.

## Integration points
- Included by transport implementations such as TCP, UDP, TTY, signal, and process code.
- Serves as the compatibility layer between raw overlapped I/O completion state and higher-level libuv callback dispatch.
- `POST_COMPLETION_FOR_REQ` is a key bridge into loop-side pending-request handling when work completes outside ordinary kernel IOCP delivery.

## Risks
- Because these are macros, misuse can hide control-flow bugs or evaluate arguments in surprising contexts.
- The status field is shared with real overlapped I/O state; incorrect manual writes can desynchronize request bookkeeping from kernel completion semantics.
- `UV_SUCCEEDED_WITHOUT_IOCP` depends on a `handle` identifier being in scope, which is convenient but brittle.

## Test/build signals
- Build signal: this header is central to Windows backend compilation; breakage here tends to fan out broadly across all async I/O code.
- Good behavioral tests are immediate-completion and error-path coverage for TCP/UDP/TTY/process requests, especially on paths that bypass IOCP or inject synthetic completions.
