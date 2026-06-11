# Research: sources/bpf-next/drivers/zorro/zorro.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/drivers/zorro/zorro.c`
- Purpose: core Zorro bus enumeration for Amiga: creates the bus device, materializes `struct zorro_dev` objects from firmware-supplied init records, registers resources, and marks free Zorro II RAM regions.
- Dependencies/integration: depends on platform probing (`amiga-zorro`), name decoration from `zorro_name_device()`, bus type from `zorro_bus_type`, and m68k memory inventory. Risks/study notes: probing includes a GVP product-ID quirk and resource-collision handling; free-RAM bitmap maintenance is early-boot policy, not generic resource management.
