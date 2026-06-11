# Research: sources/bpf-next/kernel/torture.c

Source group: `group-003941-87a14728a8f9`
Grouped report: `Docs/researches/groups/group-003941-87a14728a8f9_research.md`

## `sources/bpf-next/kernel/torture.c`
- Purpose: Shared support library for in-kernel torture tests, covering randomized sleeps, CPU hotplug churn, task shuffling, timed shutdown, stuttering, lifecycle control, and helper kthread creation.
- Important symbols:
  - Module params: `disable_onoff_at_boot`, `ftrace_dump_at_shutdown`, `verbose_sleep_frequency`, `verbose_sleep_duration`, `random_shuffle`.
  - Stop-state mediation: `fullstop`, `fullstop_mutex`, `torture_must_stop()`, `torture_must_stop_irq()`, `torture_shutdown_absorb()`.
  - Timing helpers: `torture_hrtimeout_ns/us/ms/jiffies/s()`.
  - CPU hotplug path under `CONFIG_HOTPLUG_CPU`: `torture_offline()`, `torture_online()`, `torture_onoff()`, stats counters, `torture_num_online_cpus()`.
  - Randomness: `torture_random()` with LCG state refresh via `local_clock()`.
  - Task shuffling: `torture_shuffle_task_register()`, `torture_shuffle_tasks()`, `torture_shuffle_init()`.
  - Auto-shutdown/stutter: `torture_shutdown_init()`, `torture_stutter_init()`, their worker threads and cleanups.
  - Module lifecycle: `torture_init_begin/end()`, `torture_cleanup_begin/end()`, `_torture_create_kthread()`, `_torture_stop_kthread()`.
- Dependencies/configuration:
  - Depends broadly on kthreads, reboot notifier, CPU hotplug APIs, hrtimers, scheduler helpers, RCU internals, and torture-specific headers/macros.
  - Several features compile away cleanly without `CONFIG_HOTPLUG_CPU`.
- Integration role:
  - Provides reusable infrastructure for higher-level torture modules rather than defining a standalone test.
  - Exports many symbols so individual torture subsystems can share consistent lifecycle, stop semantics, and timing behavior.
- Risks:
  - Global singleton state (`torture_type`, `fullstop`, shared kthread pointers) means only one torture workload is expected at a time.
  - CPU-hotplug stats and `torture_online_cpus` are intentionally approximate/test-facing; consumers must not treat them as authoritative system state.
  - Shutdown/rmmod race handling is defensive but blunt: concurrent removal and reboot is treated as illegal and may leave threads parked.
  - `torture_random()` is deliberately crude; sufficient for desynchronization, not for any stronger randomness requirement.
- Study notes:
  - The file is mostly orchestration and exported utility, not a test algorithm.
  - The “stutter” and “shuffle” mechanisms are aimed at provoking scheduler/dyntick/RCU corner cases by varying load placement and pauses.
