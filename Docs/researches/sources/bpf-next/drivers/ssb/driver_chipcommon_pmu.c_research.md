# Research: sources/bpf-next/drivers/ssb/driver_chipcommon_pmu.c

Source group: `group-003314-9224f5aa4ccb`
Grouped report: `Docs/researches/groups/group-003314-9224f5aa4ccb_research.md`

## `sources/bpf-next/drivers/ssb/driver_chipcommon_pmu.c`
- Purpose: PMU-specific support for ChipCommon, especially PLL programming, resource dependency setup, voltage control, and chip-specific control clock queries.
- Important symbols: `ssb_pmu_init`, `ssb_pmu_set_ldo_voltage`, `ssb_pmu_set_ldo_paref`, `ssb_pmu_get_alp_clock`, `ssb_pmu_get_cpu_clock`, `ssb_pmu_get_controlclock`, `ssb_pmu_spuravoid_pllupdate`, plus PMU0/PMU1 PLL tables.
- Dependencies/integration: called from `ssb_chipcommon_init`; uses chip IDs and PMU revision to select hand-built PLL/resource recipes. Some crystal frequency input is sourced from BCM47xx NVRAM.
- Configuration/ABI: only active when `SSB_CHIPCO_CAP_PMU` is set; several exported helpers are consumed by chipcommon and embedded/watchdog code.
- Risks: this is table-driven but still highly chip-specific. Unknown chip IDs emit errors and often return 0 clocks, which can cascade into bad timing elsewhere. PLL programming sequences include polling, delays, and power resource bit twiddling that are fragile to undocumented variants.
- Study notes: split the file mentally into four areas: low-level PLL/regctl I/O, PLL init tables, PMU resource tables, and exported clock/voltage helpers.
