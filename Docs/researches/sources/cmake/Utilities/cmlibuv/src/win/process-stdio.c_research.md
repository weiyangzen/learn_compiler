# Research: sources/cmake/Utilities/cmlibuv/src/win/process-stdio.c

## Purpose
This file implements Windows child-process stdio handle preparation for libuv. It constructs the reserved stdio buffer passed through `STARTUPINFO`, duplicates or synthesizes inheritable handles for each child fd slot, and provides helpers for inheritance cleanup, buffer validation, and handle extraction.

## Important APIs/data structures
- Public/internal APIs: `uv_disable_stdio_inheritance`, `uv__stdio_create`, `uv__stdio_destroy`, `uv__stdio_noinherit`, `uv__stdio_verify`, `uv__stdio_size`, `uv__stdio_handle`.
- Helper functions: `uv__duplicate_handle`, `uv__duplicate_fd`, `uv__create_nul_handle`.
- Packed buffer layout macros:
  - `CHILD_STDIO_SIZE`
  - `CHILD_STDIO_COUNT`
  - `CHILD_STDIO_CRT_FLAGS`
  - `CHILD_STDIO_HANDLE`
- CRT flag constants: `FOPEN`, `FEOFLAG`, `FCRLF`, `FPIPE`, `FNOINHERIT`, `FAPPEND`, `FDEV`, `FTEXT`.

## Control flow
- `uv_disable_stdio_inheritance` clears `HANDLE_FLAG_INHERIT` on the process stdio handles and, if the current startup stdio reserve buffer looks valid, also marks its stored handles non-inheritable.
- `uv__stdio_create` is the core builder:
  - normalizes `stdio_count` into the supported Windows range and guarantees at least 3 slots;
  - allocates a packed buffer and preinitializes all handle slots to `INVALID_HANDLE_VALUE`;
  - iterates each child fd specification and handles four cases: `UV_IGNORE`, `UV_CREATE_PIPE`, `UV_INHERIT_FD`, and `UV_INHERIT_STREAM`.
- For ignored stdin/stdout/stderr, it opens `NUL` with direction-appropriate access so the child always gets sane first-three descriptors.
- For `UV_CREATE_PIPE`, it asks `uv__create_stdio_pipe_pair` to build a connected pipe pair, keeps the parent side in a `uv_pipe_t`, and stores the child side in the buffer.
- For inherited fds or streams, it duplicates the underlying OS handle as inheritable and derives CRT mode flags from `GetFileType` or stream type.
- On error, `uv__stdio_create` destroys the partially built buffer with `uv__stdio_destroy`.
- The remaining helpers free the packed buffer, clear inheritability on its handles, validate its shape and bounds, compute its byte size, and read a handle back out by index.

## Dependencies
- `uv.h` and `internal.h` for process options, stream types, and pipe-pair creation.
- `handle-inl.h` for safe fd-to-handle conversion through `uv__get_osfhandle`.
- Windows process and handle APIs such as `GetStdHandle`, `SetHandleInformation`, `DuplicateHandle`, `CreateFileW`, and `GetStartupInfoW`.
- CRT `<io.h>` for descriptor interop.

## Integration points
- Process spawning code elsewhere in the Windows backend depends on `uv__stdio_create` to populate the `STARTUPINFO` reserved stdio block before `CreateProcess`.
- `pipe.c` provides `uv__create_stdio_pipe_pair`, so process stdio and pipe subsystems are tightly coupled.
- `uv_disable_stdio_inheritance` is a process-global hygiene step used to prevent accidental handle leakage into children.
- `uv__stdio_verify` and `uv__stdio_noinherit` work with the Windows `STARTUPINFO.lpReserved2/cbReserved2` convention, not only with freshly created buffers.

## Risks
- The packed buffer is low-level and layout-sensitive; any size/count mismatch would corrupt child stdio setup.
- The code carries Windows/CRT quirks explicitly, including `_get_osfhandle` returning `-2` and stdio slots 0-2 sometimes being invalid.
- Child handle inheritance safety depends on clearing inherit flags everywhere needed; partial failures can leak unrelated handles into spawned children.
- `UV_INHERIT_STREAM` only supports specific stream types and states, so callers can get `ERROR_NOT_SUPPORTED` for not-yet-connected or already-closed streams.

## Test/build signals
- Successful Windows process-spawn tests should exercise all four stdio modes: ignore, create pipe, inherit fd, and inherit stream.
- The guaranteed `NUL` fallback for the first three descriptors is a specific behavioral signal for tests that spawn processes with partially unspecified stdio arrays.
- Buffer helpers (`uv__stdio_verify`, `uv__stdio_size`, `uv__stdio_handle`) suggest there is or should be validation around `STARTUPINFO.lpReserved2` interop and inherited-buffer cleanup.
- Because the code depends on named-pipe pair creation from `pipe.c`, process stdio tests also indirectly validate that pipe backend.
