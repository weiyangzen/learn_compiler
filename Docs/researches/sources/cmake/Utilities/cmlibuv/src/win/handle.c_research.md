# Research: sources/cmake/Utilities/cmlibuv/src/win/handle.c

## Purpose
This file provides generic Windows-side libuv handle utilities: type inference for file descriptors, query helpers for active/closing state, the central `uv_close` dispatcher, and thin wrappers for converting between CRT file descriptors and native Windows handles.

## Important APIs/data structures
- Public APIs: `uv_guess_handle`, `uv_is_active`, `uv_close`, `uv_is_closing`, `uv_get_osfhandle`, `uv_open_osfhandle`.
- Handle types dispatched in `uv_close`: TCP, named pipe, TTY, UDP, poll, timer, prepare, check, idle, async, signal, process, fs event, and fs poll.
- Shared close helpers/macros from `handle-inl.h`: `uv__handle_closing`, `uv__want_endgame`.

## Control flow
- `uv_guess_handle` converts a CRT fd to a native handle and asks Windows for its type. Character devices with a valid console mode become `UV_TTY`; pipes become `UV_NAMED_PIPE`; disks become `UV_FILE`; anything else falls back to `UV_UNKNOWN_HANDLE`.
- `uv_is_active` reports whether `UV_HANDLE_ACTIVE` is set and the handle is not closing.
- `uv_close` is the main type switch. It rejects double-close via assertion, stores the user close callback, and then dispatches to the handle-specific close routine or, for loop watchers, stops the watcher, marks it closing, and queues endgame directly.
- `uv_is_closing` checks whether either closing or closed bits are set.
- `uv_get_osfhandle` and `uv_open_osfhandle` expose conversion between CRT and OS handle forms.

## Dependencies
- `uv.h` for public handle types and API declarations.
- `internal.h` for internal handle-specific close routines.
- `handle-inl.h` for generic close-state helpers.
- Windows file-type probing APIs such as `GetFileType` and `GetConsoleMode`.
- CRT `<io.h>` for `_open_osfhandle`.

## Integration points
- `uv_close` is the common entry point used by callers regardless of handle subtype; all Windows backends must integrate with its dispatch rules.
- This file delegates actual resource teardown to subtype-specific implementations in other Windows backend files such as `pipe.c`, `poll.c`, and loop watcher code.
- `uv_guess_handle` is likely used during stdio and stream initialization to map inherited descriptors into libuv abstractions.

## Risks
- Adding a new handle type requires updating this dispatch switch; otherwise `uv_close` will hit `abort()`.
- Type inference from `GetFileType` is necessarily lossy, especially for `FILE_TYPE_CHAR`, where console mode probing distinguishes console from ordinary files.
- Double-close detection is debug/assert-based rather than a graceful runtime error.
- `uv_open_osfhandle` passes mode `0` to `_open_osfhandle`, so caller assumptions about text/binary mode are outside this file.

## Test/build signals
- Windows close-path tests for every handle family indirectly validate this file because `uv_close` is the central dispatch point.
- `uv_guess_handle` should be covered by tests around stdio, pipes, regular files, and console handles.
- Successful builds require all referenced subtype close routines declared in `internal.h` to be linked on Windows.
