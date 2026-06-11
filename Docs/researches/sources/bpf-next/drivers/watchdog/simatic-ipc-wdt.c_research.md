# Research: sources/bpf-next/drivers/watchdog/simatic-ipc-wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/simatic-ipc-wdt.c`
Siemens SIMATIC IPC watchdog driver for two platform modes (`227E`, `427E`), programming watchdog enable/trigger I/O ports and optionally a secondary SAFE_EN_N control bit via GPIO/P2SB-derived MMIO. Core pieces are the timeout lookup table `wd_timeout_table`, `wd_{start,stop,ping,set_timeout}`, `wd_setup()`, `wd_secondary_enable()`, and the single global `wdd_data`; timeout requests are snapped to the closest supported discrete value with `find_closest()`. Dependencies include x86 platform data (`simatic-ipc-base.h`, `p2sb.h`), I/O region ownership, and devm watchdog registration; the main risk is shared global device state and mode-specific resource flow that would not scale to concurrent instances.
