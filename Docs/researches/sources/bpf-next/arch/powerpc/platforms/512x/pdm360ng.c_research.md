# Research: sources/bpf-next/arch/powerpc/platforms/512x/pdm360ng.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/512x/pdm360ng.c`
Purpose: board support for ifm PDM360NG, with optional ADS7846 touchscreen GPIO/penirq preparation layered on shared MPC512x init. Important symbols: touchscreen path `pdm360ng_penirq_init()`, SPI-bus notifier `pdm360ng_touchscreen_notifier_call()` that injects `ads7846_platform_data`, and board lifecycle hooks `pdm360ng_init()` / `pdm360ng_probe()`. Dependencies are conditional on touchscreen config, using GPIO MMIO, SPI bus notifier APIs, and shared MPC512x code. Integration role: custom `init` runs shared init plus touchscreen setup; machine definition otherwise reuses generic MPC512x hooks. Risks/study notes: the touchscreen hookup depends on a notifier-based late platform-data mutation instead of pure DT description, so it is compatibility glue more than modern infrastructure.
