# Research: sources/gcc/libgcc/libgcov-interface.c

## Purpose
Exposes the user-facing gcov control entry points and process wrappers around the lower-level driver. It provides locking, reset/dump APIs, and fork/exec wrappers that preserve profiling correctness across process changes.

## Important APIs/data structures
- Locking API: `__gcov_lock`, `__gcov_unlock`, global mutex `__gcov_mx`.
- User-visible control: `__gcov_reset`, `__gcov_reset_int`, `__gcov_dump`, `__gcov_dump_int`.
- Process wrappers: `__gcov_fork`, `__gcov_execl`, `__gcov_execlp`, `__gcov_execle`, `__gcov_execv`, `__gcov_execvp`, `__gcov_execve`.
- Internal traversal helper `gcov_clear`.

## Control flow
When enabled, locking is initialized either statically or through a `__gthread_once` one-time init path. Reset walks either the master root list or the local root and zeroes active counters for each owned function. Dump similarly traverses roots and delegates actual file emission to `__gcov_dump_one`. The exec wrappers all follow the same pattern: dump counters before `exec*`, and if the `exec` call fails, reset counters to avoid double-counting when execution continues in the old process. `__gcov_fork` resets counters in the child after reinitializing the mutex.

## Dependencies
- `libgcov.h` for gcov types and root state.
- `gthr.h` for mutex primitives and one-time initialization.
- libc varargs, `alloca`, and `exec*` / `fork` APIs when libc is available.

## Integration points
- Provides the symbols applications can call manually for region-of-interest profiling.
- Sits above `libgcov-driver.c`, which does actual file writing.
- Hooks into process lifecycle behavior that compiler instrumentation alone cannot handle.

## Risks
- Child-after-fork behavior is intentionally special and assumes the child is single-threaded until it resets state.
- The exec wrappers must only reset on failure; incorrect ordering would lose valid profile data.
- Locking depends on the selected `gthr` backend and its active-thread detection semantics.

## Test/build signals
- Build signal is compilation under selected `L_gcov_*` feature macros.
- Runtime signals include successful manual `__gcov_dump`/`__gcov_reset` use and absence of duplicated counts across `fork`/failed `exec`.
