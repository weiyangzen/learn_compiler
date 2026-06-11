# Research: sources/bpf-next/drivers/firmware/efi/libstub/primary_display.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/primary_display.c`
- Purpose: allocate/free a `sysfb_display_info` block and publish it through an EFI configuration table.
- Important symbols/config: `__alloc_primary_display()`, `free_primary_display()`, `LINUX_EFI_PRIMARY_DISPLAY_TABLE_GUID`.
- Dependencies: pool allocation and config-table installation.
- Integration role: fallback mechanism for sharing primary display data with the kernel when direct symbol linkage is unavailable, especially zboot/decompressor scenarios.
- Risks/study notes: allocation uses `EFI_ACPI_RECLAIM_MEMORY` so the table survives into the kernel; free path removes the config table first.
