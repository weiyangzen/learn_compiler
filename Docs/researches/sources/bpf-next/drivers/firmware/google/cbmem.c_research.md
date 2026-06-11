# Research: sources/bpf-next/drivers/firmware/google/cbmem.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/google/cbmem.c`
Purpose: export individual coreboot CBMEM entries into sysfs, including raw read/write access. Important symbols are `struct cbmem_entry`, binary attribute `mem`, RO attributes `address`/`size`, and probe handler `cbmem_entry_probe()`. Dependencies: coreboot bus/device types from `coreboot_table.h`, `devm_memremap()`, and sysfs bin attributes. Integration role: each `LB_TAG_CBMEM_ENTRY` becomes a device with metadata and a writable mapped memory file. Risks/study notes: `mem_write()` mutates mapped firmware memory directly, so this is a powerful/debug-oriented interface.
