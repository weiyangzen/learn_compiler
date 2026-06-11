# Research: sources/bpf-next/drivers/mtd/devices/mtd_intel_dg.c

Source group: `group-002331-01860d2023c7`
Grouped report: `Docs/researches/groups/group-002331-01860d2023c7_research.md`

## `sources/bpf-next/drivers/mtd/devices/mtd_intel_dg.c`
- Purpose: MTD driver for Intel discrete GPU NVM regions exposed through an auxiliary device and register-driven MEM/NVM access interface.
- Important symbols: `struct intel_dg_nvm` owns refcounting, runtime-PM device, MMIO bases, region table, and master `mtd_info`; `idg_read()/idg_write()/idg_erase()` implement region-relative access with hardware-specific alignment and 1 KiB boundary workarounds; `intel_dg_nvm_init()` validates signature, reads descriptor/access map, and populates readable/writable region metadata; `intel_dg_nvm_init_mtd()` publishes readable regions as MTD partitions.
- Dependencies: auxiliary bus (`intel_dg_nvm_aux.h`), MMIO accessors including 64-bit non-atomic helpers, runtime PM, MTD partitions, flexible-array allocation helpers.
- Integration role: Turns multiple firmware-defined GPU NVM regions into one partitioned MTD device while preserving per-region access permissions and GPU power-management requirements.
- Risks/study notes: region selection is based on linear address search in `idg_nvm_get_region()` and callers truncate operations to a single region segment at a time; erase/write/read all depend on runtime PM and a mutex, so failures in RPM or MMIO error bits abort the request; `mtd.type` is set to `MTD_DATAFLASH` despite NOR-like semantics, which is notable when comparing behavior expectations.
