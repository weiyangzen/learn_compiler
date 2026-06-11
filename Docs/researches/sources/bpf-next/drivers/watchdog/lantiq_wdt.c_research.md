# Research: sources/bpf-next/drivers/watchdog/lantiq_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/lantiq_wdt.c`
- Purpose/integration: Lantiq SoC watchdog driver with platform/DT matching and optional bootstatus extraction through syscon-backed reset-cause registers.
- Key symbols/dependencies: Watchdog access requires a two-password sequence via `LTQ_WDT_CR_PW1/PW2`; runtime is based on `clk_get_io()` divided by `LTQ_WDT_DIVIDER`; compatible-specific helpers read reset status from either `regmap` phandle style.
- Risks/study notes: Timeout programming writes raw `wdt->timeout * clk_rate` into a 16-bit reload field, so effective max timeout is tightly bound to runtime clock; if hardware is already enabled, probe immediately overwrites settings and marks `WDOG_HW_RUNNING`; there is no explicit `.set_timeout` op, so timeout changes are limited.
