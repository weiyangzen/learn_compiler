# Research: sources/bpf-next/drivers/firmware/efi/rci2-table.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/rci2-table.c`
- Purpose: validate and export Dell Runtime Configuration Interface Table v2 to `/sys/firmware/efi/tables/rci2`.
- Important symbols/config: `rci2_table_phys`, `efi_rci2_sysfs_init()`, local header struct and checksum helper, `BIN_ATTR_SIMPLE_ADMIN_RO(rci2)`.
- Dependencies: `memremap`, sysfs/kobject, EFI table address discovered earlier.
- Integration role: kernel-side table exposure for user-space tooling consuming RCI2 firmware data.
- Risks/study notes: verifies signature, nonzero length, and 16-bit checksum before sysfs registration; uses `late_initcall`.
