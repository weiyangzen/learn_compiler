# Research: sources/bpf-next/arch/arm/mach-zynq/common.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-zynq/common.c`
- Purpose: main Zynq DT machine file handling low-memory reservation, SoC revision discovery, SCU mapping, clock/timer/IRQ init, OF population, and late PM setup.
- Important symbols: `zynq_scu_base`; `zynq_memory_init()` reserves first 512 KiB for DMA constraints; `zynq_get_revision()` reads devcfg version; `zynq_init_machine()` registers a SOC device and populates DT; `zynq_timer_init()`, `zynq_map_io()`, `zynq_irq_init()`, and `DT_MACHINE_START`.
- Dependencies/integration: uses SLCR helpers, Zynq clock init, `soc_device_register()`, SCU mapping from `scu_a9_get_base()`, and Zynq SMP ops.
- Risks/study notes: revision and device ID are runtime-discovered from MMIO; failure to map SCU or devcfg leads to degraded or aborted platform setup.
