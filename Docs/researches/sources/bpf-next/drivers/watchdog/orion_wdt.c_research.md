# Research: sources/bpf-next/drivers/watchdog/orion_wdt.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/orion_wdt.c`
Marvell Orion/Armada watchdog driver with several SoC-specific clocking/start-stop quirks, optional pretimeout IRQs, and DT compatibility fallback logic for legacy register layouts. Core abstractions are `struct orion_watchdog_data`, SoC-specific `clock_init/start/stop/enabled` hooks, and resource handling for the main timer, reset-out register, and optional reset-out-mask register. Risks: `orion_wdt_info.options` is mutable global state and gets `WDIOF_PRETIMEOUT` ORed at probe time, and the driver advertises `WDIOF_SETTIMEOUT` but provides no `.set_timeout` op.
