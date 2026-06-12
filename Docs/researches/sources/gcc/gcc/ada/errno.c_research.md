# Research: sources/gcc/gcc/ada/errno.c

## Purpose
Makes C `errno` readable and, on most targets, writable from Ada code by wrapping it in callable functions. This avoids direct variable import issues when `errno` is macro-based or thread-local.

## Important APIs/Data Structures
- `int __get_errno(void)`
- `void __set_errno(int err)` except on Android, where only the getter is built.
- No custom data structures; the file exclusively bridges to libc `errno`.

## Control Flow
- `_REENTRANT` and `_THREAD_SAFE` are defined before including `errno.h` to obtain the correct thread-aware declaration model.
- `__get_errno` returns the current thread’s `errno`.
- `__set_errno` assigns to `errno` unless `__ANDROID__` excludes it at compile time.

## Dependencies
- C library `errno.h`.
- Platform-specific `errno` implementation details, especially thread-local semantics.

## Integration Points
- Used by Ada POSIX bindings and runtime code needing to inspect or seed `errno`.
- Typically paired with other low-level bridge files rather than higher-level compiler logic.

## Risks
- Behavior assumes `errno` is writable through assignment where supported.
- Android exclusion means consumers must tolerate missing setter support.
- Cross-thread expectations must remain aligned with the C library’s thread-local model.

## Test/Build Signals
- Simple build target listed in the Ada GCC-interface makefile as `errno.o`.
- Runtime tests should verify per-thread correctness and setter/getter round-trips on supported platforms.
