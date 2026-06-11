# Research: sources/bpf-next/drivers/bcma/driver_chipcommon_pmu.c

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/bcma/driver_chipcommon_pmu.c`
- Purpose: BCMA PMU and PLL programming layer.
- Important symbols/config: PMU register helpers (`bcma_chipco_pll_*`, `*_maskset`), `bcma_pmu_early_init()/init()`, clock queries (`bcma_pmu_get_alp_clock()`, `bcma_pmu_get_bus_clock()`, `bcma_pmu_get_cpu_clock()`), resource-mask setup, chip-specific workarounds, `bcma_pmu_spuravoid_pllupdate()`.
- Dependencies: ChipCommon PMU register space, chip ID/package/revision decoding, delay/polling helpers, bus/core topology.
- Integration role: provides clock-frequency discovery and chip bring-up programming that higher BCMA code depends on for watchdog timing, CPU/bus clock reporting, and RF/PLL tuning.
- Risks/study notes: implementation is dominated by chip-specific magic constants and fallback defaults; unsupported chip IDs often degrade to warnings plus generic clocks; `spuravoid` handling indexes chip-specific tables directly, so valid caller-supplied modes are assumed rather than validated here.
