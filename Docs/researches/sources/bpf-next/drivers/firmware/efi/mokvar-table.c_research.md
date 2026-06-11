# Research: sources/bpf-next/drivers/firmware/efi/mokvar-table.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/mokvar-table.c`
- Purpose: validate EFI MOK variable config table early, map it later, expose entries to kernel code and sysfs.
- Important symbols/config: `efi_mokvar_table_init()`, `efi_mokvar_entry_next()`, `efi_mokvar_entry_find()`, `efi_mokvar_sysfs_init()`, `efi_mokvar_sysfs_read()`.
- Dependencies: EFI memmap lookup/reservation, early_memremap/memremap, sysfs/kobject/bin_attribute, capability checks.
- Integration role: gives the kernel a robust alternative to volatile EFI variables for Machine Owner Key state passed by bootloaders.
- Risks/study notes: table has no global header, so validation walks variable-sized entries until a null sentinel; sysfs reads are gated by `CAP_SYS_ADMIN`.
