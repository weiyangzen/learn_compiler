# Research: sources/bpf-next/kernel/watchdog.c

Source group: `group-003954-b6ff2d998d83`
Grouped report: `Docs/researches/groups/group-003954-b6ff2d998d83_research.md`

## `sources/bpf-next/kernel/watchdog.c`
- Purpose: top-level lockup detector orchestration for both soft lockups and hard lockups. It owns global policy, boot/sysctl configuration, per-CPU softlockup timers, reporting, and coordination with architecture- or backend-specific hardlockup implementations.
- Important symbols/configuration:
  - Global knobs: `watchdog_enabled`, `watchdog_user_enabled`, `watchdog_hardlockup_user_enabled`, `watchdog_softlockup_user_enabled`, `watchdog_thresh`, `watchdog_cpumask`.
  - `lockup_detector_update_enable()` derives the active bitmask from user settings and backend availability.
  - Weak hooks define the backend contract: `watchdog_hardlockup_probe/enable/disable/stop/start()`. `watchdog_buddy.c` and `watchdog_perf.c` implement these.
  - Boot parameters: `nmi_watchdog=`, `softlockup_panic=`, `nowatchdog`, `nosoftlockup`, `watchdog_thresh=`.
  - Hardlockup-with-hrtimer-counts path (`CONFIG_HARDLOCKUP_DETECTOR_COUNTS_HRTIMER`) tracks `hrtimer_interrupts`, missed samples, explicit touch state, and reports via `watchdog_hardlockup_check()`.
  - Softlockup core:
    - `sample_period` is derived in `set_sample_period()` as `2 * watchdog_thresh / NUM_SAMPLE_PERIODS`.
    - Per-CPU timestamps `watchdog_touch_ts` and `watchdog_report_ts` drive `is_softlockup()`.
    - `watchdog_timer_fn()` is the recurring hrtimer callback: kicks hardlockup detection, schedules `softlockup_fn()` via `stop_one_cpu_nowait()`, updates stats, and emits reports/panic if overdue.
  - Optional interrupt-storm diagnostics (`CONFIG_SOFTLOCKUP_DETECTOR_INTR_STORM`) maintain sampled CPU-time buckets and top IRQ counts.
  - Reconfiguration path: `__lockup_detector_reconfigure()`, `lockup_detector_reconfigure()`, `proc_watchdog_update()`.
  - Userspace control surface: sysctls for `watchdog`, `watchdog_thresh`, `watchdog_cpumask`, `soft_watchdog`, `nmi_watchdog`, panic modes, sys-info masks, and all-CPU backtrace toggles.
  - Init flow: `lockup_detector_init()`, delayed retry via `lockup_detector_retry_init()`, and `late_initcall_sync(lockup_detector_check)`.
- Dependencies/integration role:
  - Integrates with hrtimers, CPU hotplug, sysctl, workqueues, completions, stop-machine helpers, KVM guest-pause detection, IRQ accounting, scheduler/clock APIs, `sched_ext` hooks (`scx_hardlockup()`, `scx_softlockup()`), and system-info dump helpers.
  - Acts as the policy/control plane while delegating hardlockup sensing to a backend.
- Risks:
  - Heavily configuration-dependent; behavior changes substantially across `CONFIG_SOFTLOCKUP_DETECTOR`, `CONFIG_HARDLOCKUP_DETECTOR`, sysfs/sysctl, SMP, and interrupt-storm options.
  - Concurrency is complex across hrtimer context, stop-machine work, CPU hotplug, sysctl writes, and delayed init.
  - There are several typo-like identifiers/comments (`WATCHDOG_SOFTOCKUP_ENABLED`, comment misspellings) that are harmless if consistent but make grep-based study less reliable.
  - False-positive avoidance is a major theme: thresholds, touched timestamps, guest-pause clearing, sync print locks, and delayed backend retry all exist to reduce spurious reports.
- Study notes:
  - Read this as three layers: global policy/config, per-CPU softlockup machinery, and pluggable hardlockup backend contract.
  - `watchdog_timer_fn()` is the main execution path worth tracing end-to-end.
  - The file also documents kernel operator interfaces well: boot params, `/proc/sys/kernel/*`, sysfs counters, and poweroff suppression.
