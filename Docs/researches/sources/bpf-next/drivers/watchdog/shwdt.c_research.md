# Research: sources/bpf-next/drivers/watchdog/shwdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/shwdt.c`
Platform-driver watchdog for SuperH CPUs using the watchdog framework plus an internal kernel timer to keep very short hardware overflow intervals alive while userspace only services a longer `heartbeat`. Important symbols are `clock_division_ratio`, `heartbeat`, global `next_heartbeat`, `struct sh_wdt`, `sh_wdt_ping()` timer callback, and `sh_wdt_{start,stop,keepalive,set_heartbeat}`; the actual hardware accessors come from `asm/watchdog.h`. Integration is with `platform_driver`, optional clocks, PM runtime, and `watchdog_register_device`; main study risk is the mix of per-device state with globals (`heartbeat`, `next_heartbeat`, and static `sh_wdt_dev`), which limits multi-instance safety and makes timing behavior architecture-sensitive.
