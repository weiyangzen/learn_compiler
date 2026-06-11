# Research: sources/bpf-next/drivers/thermal/st/Makefile

Source group: `group-003366-96db6c9adcd2`
Grouped report: `Docs/researches/groups/group-003366-96db6c9adcd2_research.md`

## `sources/bpf-next/drivers/thermal/st/Makefile`
- Purpose/integration: Compiles the ST thermal core and two concrete backends: `st_thermal.o`, `st_thermal_memmap.o`, and `stm_thermal.o`.
- Key points/risks/study: `CONFIG_ST_THERMAL` builds only the reusable core; `CONFIG_ST_THERMAL_MEMMAP` and `CONFIG_STM32_THERMAL` add platform drivers on top. This file confirms STM32 does not reuse the STi core path.
