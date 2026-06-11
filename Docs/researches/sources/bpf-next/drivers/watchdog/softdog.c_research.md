# Research: sources/bpf-next/drivers/watchdog/softdog.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/softdog.c`
Pure software watchdog implemented with `hrtimer`s, optionally panicking, ignoring reboot, or invoking `kernel_restart()`/`emergency_restart()` on expiry. Central pieces are module params (`soft_margin`, `soft_noboot`, `soft_panic`, `soft_reboot_cmd`, `soft_active_on_boot`), timers `softdog_ticktock` and `softdog_preticktock`, restart path `softdog_fire()`, and a single static `softdog_dev` registered through the watchdog core. Integration is entirely generic watchdog core plus workqueue/kthread support for reboot; study points are module refcount management with `__module_get/module_put`, fallback reboot escalation, and optional pretimeout support gated by `CONFIG_SOFT_WATCHDOG_PRETIMEOUT`.
