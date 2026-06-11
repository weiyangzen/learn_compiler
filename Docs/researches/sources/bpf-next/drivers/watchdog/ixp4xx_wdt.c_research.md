# Research: sources/bpf-next/drivers/watchdog/ixp4xx_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/ixp4xx_wdt.c`
- Purpose/integration: SoC watchdog driver for Intel IXP4xx timers, with a degraded restart-only mode for A0 IXP42x silicon.
- Key symbols/dependencies: Uses raw timer/watchdog registers at offsets `OSWT/OSWE/OSWK/OSST`, keyed writes with `IXP4XX_WDT_KEY`, and optional parent clock retrieval to compute rate-based timeouts.
- Risks/study notes: `dev->platform_data` is treated as the MMIO base instead of mapping a resource here, so integration depends on parent setup; A0 silicon intentionally registers dummy start/stop ops because normal watchdog behavior is broken; timeout max is computed from `U32_MAX / rate`.
