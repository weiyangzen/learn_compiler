# Research: sources/bpf-next/drivers/firmware/efi/esrt.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/esrt.c`
- Purpose: validates the EFI System Resource Table early, reserves its memory, then publishes top-level ESRT metadata and per-entry sysfs objects.
- Important symbols: `efi_esrt_init()`, `esrt_sysfs_init()`, `esre_create_sysfs_entry()`, top-level attrs like `fw_resource_count`, per-entry attrs like `fw_class`, `capsule_flags`.
- Dependencies: EFI config tables/memmap, memblock reservation, sysfs/kobject/kset.
- Integration role: read-only discovery surface for updatable firmware resources compatible with EFI capsules.
- Risks: only supports ESRT resource version 1 and caps `fw_resource_count` at 128 as a local sanity policy. It expects the whole table to fit in one EFI memory-map entry.
