# Research: sources/bpf-next/drivers/firmware/google/coreboot_table.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/google/coreboot_table.c`
Purpose: implement a custom `coreboot` bus and populate devices from the coreboot table. Important symbols are the private table header struct, bus match/probe/remove/uevent methods, `__coreboot_driver_register()`, `coreboot_table_populate()`, and platform probe/remove logic. Dependencies: ACPI/OF discovery of the table resource, `memremap()`, Linux device model, and `coreboot_table.h` unions for entry decoding. Integration role: foundational enumerator that turns tagged coreboot entries into child devices consumed by cbmem/framebuffer/memconsole/VPD drivers. Risks/study notes: integrity checks are minimal here beyond signature and per-entry size sanity; checksum fields are present in the on-wire header but not validated in this code.
