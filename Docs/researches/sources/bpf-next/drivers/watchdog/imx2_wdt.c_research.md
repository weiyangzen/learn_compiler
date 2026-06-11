# Research: sources/bpf-next/drivers/watchdog/imx2_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/imx2_wdt.c`
- Purpose/integration: Mainline i.MX2+ watchdog driver with DT matching across many SoCs, restart support, optional pretimeout IRQ handling, and suspend/resume integration.
- Key symbols/dependencies: Core control is through `WCR/WSR/WRSR/WICR/WMCR`; `imx2_wdt_setup()` programs timeout/reset mode, `imx2_wdt_ping()` writes the `0x5555/0xAAAA` service sequence, and `regmap` abstracts 16-bit register layout behind an MMIO clocked device.
- Risks/study notes: `imx2_wdt_set_timeout()` clamps hardware programming to `IMX2_WDT_MAX_TIME` but leaves `wdog->timeout` at the user value, relying on watchdog-core heartbeat handling via `max_hw_heartbeat_ms`; suspend behavior is SoC-dependent (`no_ping`, `fsl,suspend-in-wait`); restart path includes triple writes for i.MX6 erratum coverage.
