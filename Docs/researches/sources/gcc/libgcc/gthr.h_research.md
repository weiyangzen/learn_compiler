# Research: sources/gcc/libgcc/gthr.h

## Purpose
Defines the contract for GCC's generic threading abstraction and selects the target-specific backend via `gthr-default.h`. This file is the stable inclusion point for `libgcc` clients that need thread primitives without binding directly to a concrete threading library.

## Important APIs/data structures
- Documented required types: `__gthread_key_t`, `__gthread_once_t`, `__gthread_mutex_t`, `__gthread_recursive_mutex_t`, and optional `__gthread_cond_t`, `__gthread_t`, `__gthread_time_t`.
- Required functions/macros: `__gthread_active_p`, mutex/key helpers, once helpers, optional condition and C++11-style thread helpers.
- Policy macro `GTHREAD_USE_WEAK`, adjusted for MinGW and glibc 2.34+.

## Control flow
This header is mainly declarative. It documents the backend obligations, tweaks weak-reference policy for some platforms, includes `gthr-default.h`, and uses visibility pragmas when exports are not hidden.

## Dependencies
- Backend selection through `gthr-default.h`.
- Compile-time feature macros such as `SUPPORTS_WEAK`, `__MINGW32__`, and `__GLIBC_PREREQ`.

## Integration points
- Included by runtime code like `libgcov-interface.c`.
- Serves as the common contract for `gthr-posix.h`, `gthr-single.h`, and other target backends.
- Affects `libsupc++`/`libstdc++` behavior through optional condition-variable and timed-lock interfaces.

## Risks
- The file itself is thin, but incorrect weak-link policy can cause subtle runtime activation bugs.
- Contract drift between this header and backend implementations would break callers in hard-to-diagnose ways.

## Test/build signals
- Build-time signal is that the selected `gthr-default.h` satisfies the documented API.
- Platform-specific behavior is implied by the MinGW and glibc weak-link toggles, especially for shared/static thread linkage cases.
