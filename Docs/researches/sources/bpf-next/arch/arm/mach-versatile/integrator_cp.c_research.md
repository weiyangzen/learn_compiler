# Research: sources/bpf-next/arch/arm/mach-versatile/integrator_cp.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-versatile/integrator_cp.c`
- Purpose: Integrator/CP DT machine support with static mappings, MMC status callback, sched_clock from CM counter, IRQ init, and OF population.
- Important symbols: `intcp_io_desc`, `mmc_status()`, `mmc_data`, `intcp_read_sched_clock()`, `intcp_init_early()`, `intcp_auxdata_lookup`, and `DT_MACHINE_START(INTEGRATOR_CP_DT, ...)`.
- Dependencies/integration: uses syscon regmap for core-module counter and maps CP syscon for MMC interrupt latch handling.
- Risks/study notes: MMC card-insertion handling explicitly works around a sticky interrupt condition; sched_clock silently skips registration if syscon lookup fails.
