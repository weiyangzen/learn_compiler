# Research: sources/bpf-next/drivers/soc/ti/smartreflex.c

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/ti/smartreflex.c`
- Purpose: OMAP SmartReflex driver managing SR IP v1/v2 register programming, class-driver callbacks, auto-compensation lifecycle, interrupt handling, and debugfs.
- Important symbols: global `sr_class`, `sr_register_class()`, `sr_enable()/disable()`, `sr_configure_errgen()`, `sr_configure_minmax()`, `omap_sr_enable()/disable()`, `omap_sr_probe()`.
- Dependencies/integration: depends on platform data (`omap_sr_data`), voltage domain helpers, class callbacks (`enable/configure/disable/notify`), clocks, optional IRQs, and debugfs.
- Risks: global singleton class registration means one SmartReflex class policy for all instances; late init is list-based and loosely coupled; `sr_enable()` sets `sr->enabled = 1` on the shared exit path even if `sr_class->configure()` failed, which looks like a real state-tracking bug.
- Study notes: there are two programming styles: error-generator-based AVS and min/max averaging; the driver mostly provides register plumbing while policy lives in the class driver.
