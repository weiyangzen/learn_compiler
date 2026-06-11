# Research: sources/bpf-next/drivers/watchdog/intel-mid_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/intel-mid_wdt.c`
- Purpose/integration: Intel MID/Merrifield watchdog driver layered on SCU IPC, with a fixed 15-second pretimeout baked into the start message and a warning IRQ that panics the kernel.
- Key symbols/dependencies: `wdt_command()` sends IPC `IPC_WATCHDOG` subcommands through `intel_scu_ipc_dev_command_with_size()`, `mid_wdt_irq()` calls `panic("Kernel Watchdog")`, and platform data supplies probe hooks plus IRQ number.
- Risks/study notes: `watchdog_info` advertises `WDIOF_SETTIMEOUT` but `watchdog_ops` has no `.set_timeout`, so timeout mutability is limited to default/core state; watchdog is forcibly restarted in probe because firmware/U-Boot may leave it active with unknown settings; driver is hard-dependent on platform data and SCU IPC availability.
