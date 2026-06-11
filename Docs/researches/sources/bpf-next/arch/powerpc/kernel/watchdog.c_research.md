# Research: sources/bpf-next/arch/powerpc/kernel/watchdog.c

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/watchdog.c`
- Purpose: PowerPC hard-lockup watchdog using per-CPU heartbeat timers plus a soft-NMI local detector and SMP cross-CPU detector.
- Important symbols/config: `soft_nmi_interrupt`, `watchdog_timer_fn`, `watchdog_hardlockup_start/stop/probe`, `watchdog_smp_panic`, and shared masks/timestamps like `wd_cpus_enabled`, `wd_smp_cpus_pending`, `wd_smp_cpus_stuck`. Timeouts are derived from `watchdog_thresh`, timebase frequency, and optional pseries percentage adjustment.
- Integration/risk/study notes: depends on hrtimers, NMI IPIs, PACA/irq tracing, `sys_info`, and console flush behavior for NMI printk. Main study point is the lockless-plus-locked pending-mask protocol that avoids false positives while allowing stuck CPUs to be reported or recovered.
