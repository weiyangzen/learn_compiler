# Research: sources/bpf-next/tools/testing/selftests/timers/posix_timers.c

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/timers/posix_timers.c`
Purpose: large POSIX timers regression suite covering interval timers, POSIX timers on process/thread CPU clocks, signal routing, SIG_IGN behavior, rearm/delete semantics, `SIGEV_NONE`, `timer_gettime()`, overrun accounting, and exact ID restore via `prctl(PR_TIMER_CREATE_RESTORE_IDS)`. Important symbols include `check_itimer`, `check_timer_create`, `check_timer_distribution`, `check_sig_ign`, `check_rearm`, `check_delete`, `check_sigev_none`, `check_gettime`, `check_overrun`, and kernel-version gating for newer SIG_IGN tests. Integration role: central comprehensive timers ABI selftest. Risks/study notes: timing and signal-count expectations are fairly exact; some checks are kernel-version-conditional because semantics changed in newer kernels.
