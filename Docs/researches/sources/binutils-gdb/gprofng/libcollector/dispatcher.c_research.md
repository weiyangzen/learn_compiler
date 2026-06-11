# Research: sources/binutils-gdb/gprofng/libcollector/dispatcher.c

Source group: `group-000460-51dd3b594080`
Grouped report: `Docs/researches/groups/group-000460-51dd3b594080_research.md`

## `sources/binutils-gdb/gprofng/libcollector/dispatcher.c`
Purpose: Central SIGPROF/timer/thread-interposition layer that multiplexes periodic profiling, hardware-counter checks, and thread lifecycle setup.

Important symbols/configuration:
- Dispatch states: `DISPATCH_NYI`, `DISPATCH_OFF`, `DISPATCH_ON`, `DISPATCH_TST`.
- Core handler: `collector_sigprof_dispatcher(int, siginfo_t*, void*)`.
- Timer state:
  - `collector_master_thread_timerid`
  - `itimer_period_requested`
  - `itimer_period_actual`
  - `dispatcher_key` TSD key storing per-thread `timer_t`.
- Interposed libc/libpthread entry points:
  - `sigaction`, `signal`, `sigset`
  - `setitimer`
  - `sigprocmask`, `thr_sigsetmask`, `pthread_sigmask`
  - `pthread_create`
  - clone wrapper via `__collector_ext_clone_pthread`
  - versioned symbol resolution using `dlvsym` for multiple GLIBC versions.
- Thread bootstrap wrapper:
  - `CollectorArgs`
  - `collector_root()` initializes TSD, unwind state, per-thread timer, HWC LWP state, then runs user function.
- Timer helpers:
  - `collector_timer_create`, `collector_timer_settime`, `collector_timer_gettime`.
- Signal protection:
  - `protect_profiling_signals()` strips `SIGPROF`/`HWCFUNCS_SIGNAL` from mask requests while profiling.

Dependencies:
- libc/libpthread/libdl/libtimer APIs, versioned GLIBC symbols.
- Collector runtime hooks such as `__collector_ext_hwc_check`, `__collector_ext_usage_sample`, `__collector_ext_profile_handler`, `__collector_resume`, `__collector_close_experiment`, `__collector_tsd_*`, `__collector_log_write`.
- Architecture-specific signal-context conversion for SPARC.

Integration role:
- This is the runtime arbiter that keeps collector-owned signals/timers functioning even when the target program manipulates them.
- Bridges periodic SIGPROF sampling with HWC overflow handling (`hwprofile.c`) and thread creation so new LWPs inherit profiling state.
- Enforces ABI-sensitive interposition through weak aliases and symbol-version wrappers.

Risks:
- Heavy interposition on core process/thread/signal APIs is fragile across libc implementations; code already special-cases musl and many GLIBC versions.
- Signal-handler code paths must remain async-signal-safe in practice, but they call into substantial collector logic.
- `__collector_ext_itimer_set` and install/deinstall logic depend on consistent timer ownership; application timer conflicts are explicitly overridden.
- Clone varargs decoding is flags-sensitive and easy to break if clone ABI expectations shift.

Study notes:
- `SIGPROF` is treated as reserved collector infrastructure; app attempts to use `timer_create(SIGPROF)` or `ITIMER_PROF` get `EBUSY` and warnings.
- Distinction between “dispatcher installed” and “dispatch active” matters: the handler may remain installed even when collection is paused or shutting down.
- The code is Linux/glibc-centric despite some architecture portability work.
