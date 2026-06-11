# Research: sources/bpf-next/drivers/watchdog/watchdog_core.h

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/watchdog_core.h`
Internal header for the watchdog core/device layer, defining `MAX_DOGS`, `struct watchdog_core_data`, and the private interfaces between `watchdog_core.c` and watchdog char-device implementation. The struct tracks the internal `device`, `cdev`, associated `watchdog_device`, mutex, keepalive/open timing fields, hrtimer/kthread work, and core-local status bits such as `_WDOG_DEV_OPEN` and `_WDOG_ALLOW_RELEASE`; it also provides `watchdog_have_pretimeout()` and optional hrtimer-pretimeout hooks. Its integration role is to formalize core-private state not exposed to individual drivers; main study note is that many higher-level behaviors visible in drivers depend on these internal timers/status bits even though the actual char-device implementation is outside this prompt.
