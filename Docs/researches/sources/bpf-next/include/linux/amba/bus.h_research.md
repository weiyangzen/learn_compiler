# Research: sources/bpf-next/include/linux/amba/bus.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/amba/bus.h`
- Purpose: bus, device, driver, and helper definitions for AMBA/PrimeCell/CoreSight components.
- Important symbols/configuration: `struct amba_device` includes `resource`, `pclk`, periph/CID values, optional UCI info, IRQ array, and driver override; `struct amba_driver` adds AMBA-specific probe/remove/shutdown plus `id_table` and `driver_managed_dma`; ID extraction macros decode peripheral IDs; registration and device-allocation APIs are declared; helper macros build static APB/AHB device instances.
- Dependencies/integration: depends on device core, clocks, regulators, DMA parameters, resources, module tables, and optional `CONFIG_ARM_AMBA`; CoreSight UCI support uses `struct amba_cs_uci_id`.
- Risks: bus matching spans classic PrimeCell IDs plus CoreSight UCI tuples, so driver tables may need extra care; some helpers become `-EINVAL`/`false` stubs when AMBA support is disabled.
- Study notes: the split between physical `res`, logical `periphid/cid`, and optional UCI metadata is the key to understanding AMBA matching behavior.
