# Research: sources/cmake/Utilities/cmlibuv/src/unix/no-fsevents.c

## Purpose
Provides the stub filesystem-event implementation for platforms/builds where no FSEvents-style backend is available.

## Important APIs/data structures
- Functions: `uv_fs_event_init`, `uv_fs_event_start`, `uv_fs_event_stop`, `uv__fs_event_close`.
- No private data structures beyond the standard `uv_fs_event_t` signature.

## Control flow
- `uv_fs_event_init`, `uv_fs_event_start`, and `uv_fs_event_stop` all return `UV_ENOSYS`.
- `uv__fs_event_close` calls `UNREACHABLE()`, reflecting the assumption that a handle should never be closable if initialization/start were never supported.

## Dependencies
- Depends only on `uv.h`, `internal.h`, and `errno.h`.
- Uses the `UNREACHABLE` macro from `internal.h`.

## Integration points
- Serves as the fallback link target when a platform does not compile the real fs-event backends from `linux.c`, `kqueue.c`, or Apple `fsevents.c`.

## Risks
- Any call path that reaches `uv__fs_event_close` after a stubbed setup would abort, so higher-level code must avoid creating active fs-event handles on unsupported platforms.
- Behavior is intentionally minimal; feature probing must happen through returned `UV_ENOSYS`.

## Test/build signals
- Build signal: fallback translation unit for unsupported configurations.
- Tests should verify that fs-event APIs fail predictably with `UV_ENOSYS` and that callers handle capability absence cleanly.
