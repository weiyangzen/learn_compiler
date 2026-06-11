# Research: sources/bpf-next/drivers/edac/altera_edac.c

Source group: `group-001278-0dc5896f3241`
Grouped report: `Docs/researches/groups/group-001278-0dc5896f3241_research.md`

## `sources/bpf-next/drivers/edac/altera_edac.c`
- Purpose: large multi-role EDAC implementation for Altera/Intel SoCFPGA ECC blocks. It includes SDRAM-controller support, generic EDAC-device support for peripheral memories, and Arria10/Stratix10 ECC-manager plumbing.
- Important symbols/configuration: compile-time partitioning is heavy: `CONFIG_EDAC_ALTERA_SDRAM`, `OCRAM`, `L2C`, `ETHERNET`, `NAND`, `DMA`, `USB`, `QSPI`, `SDMMC`. Key private tables are `struct altr_sdram_prv_data` and `struct edac_device_prv_data`, which parameterize per-IP offsets, masks, setup hooks, injection ops, and IRQ handlers.
- Dependencies: deep DT/syscon/regmap integration, chained IRQ domains for Arria10 ECC manager, optional SMC calls for Stratix10 SDRAM ECC status/reporting, debugfs injection hooks under `CONFIG_EDAC_DEBUG`, genalloc-backed OCRAM testing, and EDAC MC/device core APIs.
- Integration role: three layers are visible. `altr_edac_driver` populates child OF devices from an ECC-manager node; `altr_sdram_edac_driver` exposes SDRAM through the EDAC MC framework; `altr_edac_device_driver` and `altr_edac_a10_driver` expose peripheral ECC blocks through the EDAC device framework, with Arria10/Stratix10 centralizing shared IRQ routing.
- Risks: error policy is aggressive for several paths: SDRAM UE and some device UEs call `panic()`, suspend is denied when SDRAM EDAC is enabled, and debugfs injection deliberately corrupts live memory/cache state. Resource/control flow is complex, especially around devres groups, secondary Port B SDMMC device creation, and 32-bit vs 64-bit IRQ handling differences.
- Study notes: this file is table-driven but not uniform. Legacy Cyclone/Arria5, Arria10, and Stratix10 paths differ materially in initialization, IRQ topology, and injection behavior, so read it as several related drivers sharing helpers rather than a single flat implementation.
