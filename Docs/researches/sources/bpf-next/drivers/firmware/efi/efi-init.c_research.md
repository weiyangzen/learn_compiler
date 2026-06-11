# Research: sources/bpf-next/drivers/firmware/efi/efi-init.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/efi-init.c`
- Purpose: non-x86 EFI bootstrap from FDT-supplied parameters. Initializes EFI system/config tables, ingests the EFI memory map into memblock, and initializes primary display handoff.
- Important symbols: `efi_init()`, `uefi_init()`, `reserve_regions()`, `init_primary_display()`, `efi_to_phys()`, `is_usable_memory()`.
- Dependencies: FDT parameter extraction (`efi_get_fdt_params()`), memmap init helpers, memblock, `sysfb_primary_display`, ESRT/MOK init hooks.
- Integration role: main early EFI bring-up path for architectures that get EFI metadata from device tree.
- Risks: `reserve_regions()` discards previously discovered memblocks except KHO scratch regions, so its ordering is critical. Memory usability is conditioned on cacheability attributes, not just EFI type.
