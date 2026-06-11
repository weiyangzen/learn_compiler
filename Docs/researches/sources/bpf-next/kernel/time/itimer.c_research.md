# Research: sources/bpf-next/kernel/time/itimer.c

Source group: `group-003938-a1211d7015fb`
Grouped report: `Docs/researches/groups/group-003938-a1211d7015fb_research.md`

## `sources/bpf-next/kernel/time/itimer.c`
- Purpose: implements legacy interval timer syscalls and signal-driven restart behavior for `ITIMER_REAL`, `ITIMER_VIRTUAL`, and `ITIMER_PROF`.
- Important symbols/config:
  - Syscall ABI: `getitimer`, `setitimer`, compat variants, and legacy `alarm` when `__ARCH_WANT_SYS_ALARM`.
  - `ITIMER_REAL` uses `current->signal->real_timer` (`hrtimer`) and `it_real_incr`.
  - CPU timers use `signal->it[CPUCLOCK_*]` and `set_process_cpu_timer()` / `thread_group_sample_cputime()`.
  - Exported integration points: `posixtimer_rearm_itimer()` and `it_real_fn()`.
- Dependencies/integration:
  - Built on hrtimer core for wall-clock timers and on POSIX CPU timer infrastructure for virtual/profiling timers.
  - Signal delivery path re-arms periodic `ITIMER_REAL` via `posixtimer_rearm_itimer()` instead of self-restart in callback.
- Risks/study notes:
  - `itimer_get_remtime()` intentionally treats pending-expired active timers as at least `1 usec`; user-visible remainder semantics are slightly non-intuitive but deliberate.
  - `do_setitimer()` loops around `hrtimer_try_to_cancel()` / `hrtimer_cancel_wait_running()` under `siglock`, so timer callback serialization matters.
  - The kernel still supports `setitimer(..., NULL, ...)` with a one-time warning, marked as a removable misfeature.
