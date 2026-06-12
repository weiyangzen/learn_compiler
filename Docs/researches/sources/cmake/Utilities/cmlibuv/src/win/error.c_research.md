# Research: sources/cmake/Utilities/cmlibuv/src/win/error.c

## Purpose
Maps Windows and Winsock error codes into libuv’s cross-platform negative error space and provides a fatal-error path for unrecoverable Windows backend failures.

## Important APIs/data structures
- `uv_translate_sys_error(int sys_errno)`: large switch mapping Win32/WSA codes to `UV_E*` values.
- `uv_translate_write_sys_error(int sys_errno)`: special-case wrapper for write-side broken-pipe conditions before falling back to the general translator.
- `uv_fatal_error(const int errorno, const char* syscall)`: formats a Windows error message, prints it to `stderr`, triggers `DebugBreak`, and aborts.

## Control flow
`uv_translate_sys_error` immediately returns non-positive inputs unchanged, assuming they are already libuv-style errors. Positive system errors go through a hand-maintained switch table that folds many Windows-specific codes into the closest libuv equivalent. Unknown codes resolve to `UV_UNKNOWN`.

`uv_fatal_error` calls `FormatMessageA`, prints either `"syscall: (code) message"` or `"(code) message"` to standard error, frees the formatted buffer if present, and then forcibly terminates through `DebugBreak()` and `abort()`. It is intended for invariants or OS failures the backend chooses not to recover from.

## Dependencies
- Includes `uv.h` and `internal.h`.
- Uses Windows message-formatting and debugging APIs: `FormatMessageA`, `LocalFree`, `DebugBreak`.
- Uses standard I/O for diagnostics.

## Integration points
- Called throughout Windows backend code whenever a raw `GetLastError()` or `WSAGetLastError()` needs translation.
- `uv_fatal_error` is used by subsystems like fs-event and fd-hash initialization when allocation or synchronization setup fails in contexts libuv treats as unrecoverable.

## Risks
- The translation table is manual; omissions or incorrect mappings surface as confusing cross-platform behavior.
- `uv_fatal_error` is intentionally process-terminating, so any unexpected path into it is severe.
- Newer Windows error codes default to `UV_UNKNOWN` until explicitly added.

## Test/build signals
- Translation correctness is best validated through table-driven tests that compare representative Win32 and Winsock codes to expected libuv errors.
- Fatal-path behavior is mostly a diagnostic aid; in practice it is harder to test directly without subprocess isolation.
