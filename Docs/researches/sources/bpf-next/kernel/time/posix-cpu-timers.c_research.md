# Research: sources/bpf-next/kernel/time/posix-cpu-timers.c

Source group: `group-003939-540ffe92977e`
Grouped report: `Docs/researches/groups/group-003939-540ffe92977e_research.md`

## `sources/bpf-next/kernel/time/posix-cpu-timers.c`
- Purpose: implements POSIX CPU-time clocks/timers for per-thread and per-process CPU accounting, including `clock_gettime`, `timer_create/set/get/del`, CPU-clock `nanosleep`, RLIMIT integration, and expiry handling.
- Important symbols/config: `posix_cputimers_group_init()`, `update_rlimit_cpu()`, `pid_for_clock()`, `cpu_clock_sample[_group]()`, `posix_cpu_timer_set()/get()/del()/rearm()`, `run_posix_cpu_timers()`, `handle_posix_cpu_timers()`, `set_process_cpu_timer()`. `CONFIG_POSIX_CPU_TIMERS_TASK_WORK` switches expiry from interrupt context to task-work context and adds wait/synchronization helpers.
- Dependencies: uses scheduler CPU accounting (`task_cputime`, `thread_group_cputime`, `task_sched_runtime`), timerqueue helpers, sighand locking, RCU lookup, tick dependency APIs (`tick_dep_set_*`, `tick_dep_clear_*`), signal delivery (`send_signal_locked`, `posix_timer_queue_signal`), and `k_clock` registration via `clock_posix_cpu`, `clock_process`, `clock_thread`.
- Integration role: this is the CPU-clock backend referenced by `posix-timers.c` for negative `clockid_t` CPU clocks and the public process/thread CPU clocks. It also feeds NO_HZ/full-dynticks by asserting tick dependencies when CPU timers are active.
- Risks: heavy concurrency surface around `it_lock`, `sighand->siglock`, RCU task lifetime, and `timer->it.cpu.firing`; subtle distinctions between armed/disarmed/SIGNAL-pending/SIGEV_NONE semantics; expiry-cache correctness (`base->nextevt`) is critical for fastpath and for disabling costly group accounting; immediate-fire paths after `timer_set` can surprise readers.
- Study notes: trace `posix_cpu_timer_set()` with `common_timer_set()` in `posix-timers.c`; compare thread vs group sampling paths; pay attention to how RLIMIT_CPU/RLIMIT_RTTIME share the same expiry caches and signal paths as POSIX timers.
