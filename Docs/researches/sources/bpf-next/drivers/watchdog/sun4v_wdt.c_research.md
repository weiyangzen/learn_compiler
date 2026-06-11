# Research: sources/bpf-next/drivers/watchdog/sun4v_wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/sun4v_wdt.c`
Hypervisor-backed watchdog for sun4v guests, where the driver fronts `sun4v_mach_set_watchdog()` and validates platform capabilities from the machine description (`mdesc`) and hypervisor API registration. Key parts are fixed bounds (`WDT_MIN_TIMEOUT`, `WDT_MAX_TIMEOUT`), simple ops `sun4v_wdt_{stop,ping,set_timeout}`, and `sun4v_wdt_init()` logic that checks `watchdog-resolution` and `watchdog-max-timeout` properties before registering a single static watchdog device. Integration is with SPARC hypervisor/mdesc interfaces rather than MMIO/IO ports; study risks are property-driven behavior and the fact that the hypervisor rounds timeout to its resolution, so requested seconds are not exact.
