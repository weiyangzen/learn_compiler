# Research: sources/gcc/libgcc/gthr-single.h

## Purpose
Implements the degenerate single-thread backend for GCC's `gthr` abstraction. It lets `libgcc` and related runtimes build on targets without thread support while still satisfying the same API surface.

## Important APIs/data structures
- Scalar typedefs for all thread primitives: `__gthread_key_t`, `__gthread_once_t`, `__gthread_mutex_t`, `__gthread_recursive_mutex_t`.
- Inline stubs for `__gthread_active_p`, key operations, mutex operations, and recursive mutex wrappers.
- `_LIBOBJC` branch with minimal libobjc thread/TLS/mutex/condition helpers and a single `thread_local_storage` pointer.

## Control flow
There is almost no dynamic control flow: the non-libobjc path returns constant success/no-op results and reports inactive threading through `__gthread_active_p() == 0`. Recursive mutex helpers delegate to the base mutex no-ops. In the `_LIBOBJC` path, initialization and thread creation return failure, while local storage reads and writes operate on a single static pointer to emulate one-thread behavior.

## Dependencies
- Only `<stddef.h>` and compile-time feature checks for `__has_attribute` / `__always_inline`.
- Libobjc-specific types and constants when `_LIBOBJC` is enabled.

## Integration points
- Used as the selected `gthr-default.h` implementation on threadless builds.
- Provides the fallback ABI expected by code including `gthr.h`.
- Lets higher layers compile uniform locking/TLS code without `#ifdef`-splitting every caller.

## Risks
- Any caller that assumes actual mutual exclusion or TLS isolation will silently get no protection.
- Returning success from mutex/key helpers can hide accidental use of threading-sensitive code on unsupported targets.
- The libobjc single static TLS slot is process-global, not real per-thread storage.

## Test/build signals
- This header is mostly validated by successful compilation and linkage on no-thread targets.
- Runtime signals are simple: `__gthread_active_p()` must remain false and callers must tolerate no-op synchronization.
- `_LIBOBJC` builds should exercise that thread creation fails predictably while local storage access still works for the single-thread case.
