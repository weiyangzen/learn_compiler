# Research: sources/bpf-next/drivers/thermal/st/Kconfig

Source group: `group-003366-96db6c9adcd2`
Grouped report: `Docs/researches/groups/group-003366-96db6c9adcd2_research.md`

## `sources/bpf-next/drivers/thermal/st/Kconfig`
- Purpose/integration: Defines ST thermal build switches: generic `ST_THERMAL`, memory-mapped STi implementation `ST_THERMAL_MEMMAP`, and STM32-specific `STM32_THERMAL`.
- Key points/risks/study: `ST_THERMAL_MEMMAP` selects `ST_THERMAL`; `STM32_THERMAL` depends on `MACH_STM32MP157` and defaults to `y`. Study note: this split mirrors the code layout into reusable ST core vs independent STM32 driver.
