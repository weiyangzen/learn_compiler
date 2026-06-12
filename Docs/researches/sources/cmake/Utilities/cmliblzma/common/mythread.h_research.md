# Research: sources/cmake/Utilities/cmliblzma/common/mythread.h

## Purpose
This header provides liblzma's portability layer for threading primitives. It normalizes thread creation, mutexes, condition variables, one-time initialization, signal-mask behavior, and timed waits across no-thread, POSIX-thread, and Windows-thread builds.

## Important APIs/Data Structures
- Configuration macros:
  - `MYTHREAD_ENABLED`
  - `MYTHREAD_POSIX`
  - `MYTHREAD_WIN95`
  - `MYTHREAD_VISTA`
- Cross-cutting helper macro: `mythread_sync(mutex)` creates a scoped lock/unlock block using nested `for` loops.
- No-thread path:
  - `mythread_once(func)` as a non-thread-safe static-boolean guard
  - `mythread_sigmask` wrapper around `sigprocmask` where applicable
- POSIX path:
  - Types: `mythread`, `mythread_mutex`, `mythread_cond`, `mythread_condtime`
  - Functions: `mythread_create`, `mythread_join`, mutex init/lock/unlock/destroy, condition init/wait/signal/timedwait/destroy, `mythread_condtime_set`, `mythread_sigmask`
- Windows path:
  - Types map to `HANDLE`, `CRITICAL_SECTION`, and either event handles or `CONDITION_VARIABLE`
  - Functions mirror the POSIX wrapper set, using `_beginthreadex`, `WaitForSingleObject`, critical sections, and sleepable condition APIs
- `mythread_condtime`: absolute timeout on POSIX, start-plus-duration tick accounting on Windows.

## Control Flow
1. The header includes `sysdefs.h` and selects one of three implementations at compile time.
2. When threading is disabled, only `mythread_once` and optionally `mythread_sigmask` exist; synchronization primitives are absent by design.
3. In the POSIX branch, wrappers directly call `pthread_*` functions and assert success on operations expected not to fail in normal use. `mythread_create` blocks all signals during thread creation to keep child threads from inheriting a partially customized mask.
4. `mythread_cond_init` attempts to use a monotonic clock for timed waits when the platform supports it, otherwise falls back to realtime.
5. `mythread_condtime_set` computes an absolute future timeout from a relative millisecond value using either `clock_gettime`/`gettimeofday`.
6. In the Windows branch, wrappers use native Win32 threading and synchronization APIs. Vista builds get `InitOnce*` and condition variables; Win95-compatible builds emulate conditions with auto-reset events.
7. Windows timed waits compute elapsed time from `GetTickCount` and derive the remaining timeout before sleeping.

## Dependencies
- `sysdefs.h` for standard headers, types, and portability macros.
- POSIX branch depends on `pthread`, signals, time APIs, and optionally condition-variable clock attributes.
- Windows branch depends on `<windows.h>` and `<process.h>`.

## Integration Points
- This header is included widely throughout vendored liblzma code; the threading model chosen in `CMakeLists.txt` directly determines which implementation compiles.
- `stream_encoder_mt.c` and related multithreaded code depend on these abstractions instead of raw platform APIs.
- `mythread_sync` gives callers a terse scoped-lock pattern that shapes code style in the rest of the library.

## Risks
- Many wrappers `assert` on failure instead of returning rich errors, so release-vs-debug behavior and fatality characteristics differ.
- `mythread_once` in the no-thread path is explicitly not thread-safe; misuse in accidentally multithreaded builds would race.
- Windows timeout tracking uses 32-bit `GetTickCount`, so very long waits can be inaccurate after wraparound.
- The Win95 condition-variable emulation is weaker than true condition variables and may differ semantically under contention.
- Signal-mask behavior is intentionally platform-specific and effectively disabled on Windows and some niche POSIX environments.

## Test/Build Signals
- The strongest build signal is which `MYTHREAD_*` macro gets defined by the parent build system.
- Tests should cover mutex/condition correctness, timed-wait expiration, and one-time initialization behavior on both POSIX and Windows configurations.
- A build with `HAVE_CLOCK_GETTIME` and `HAVE_PTHREAD_CONDATTR_SETCLOCK` should exercise the monotonic-clock condition path.
