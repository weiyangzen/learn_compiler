# Research: sources/bpf-next/drivers/watchdog/dw_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/dw_wdt.c`
- Purpose: Full-featured Synopsys DesignWare watchdog driver supporting fixed/custom TOP tables, optional pretimeout IRQ mode, reset-controller-based stop, restart, PM save/restore, and debugfs register inspection.
- Key symbols/config: `struct dw_wdt`, 16 TOP slots, `dw_wdt_handle_tops()` sorts timeout encodings by effective duration, `snps,watchdog-tops` DT property, optional IRQ enabling `WDIOF_PRETIMEOUT`, module param `nowayout`.
- Dependencies/integration: needs MMIO resource, mandatory timer clock and optional APB clock, optional shared reset control, optional IRQ, OF match `snps,dw-wdt`; probe reads hardware component parameter register to decide fixed vs custom TOP behavior.
- Risks/study notes: hardware cannot truly stop without reset control; without reset control `stop()` marks `WDOG_HW_RUNNING` and returns success; timeout handling is subtle in IRQ mode because actual reset occurs after two TOP intervals; suspend blindly saves/restores raw registers and clocks, so any external reset side effects are outside this file.
