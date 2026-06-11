# Research: sources/bpf-next/drivers/firmware/efi/memmap.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/memmap.c`
- Purpose: common kernel-side EFI memory-map mapping/unmapping helpers for early and late boot.
- Important symbols/config: `__efi_memmap_init()`, `efi_memmap_init_early()`, `efi_memmap_unmap()`, `efi_memmap_init_late()`.
- Dependencies: early_memremap/memremap, global `efi.memmap`, EFI flags.
- Integration role: canonicalizes the EFI memory map into `efi.memmap`, first via scarce early mappings and later via persistent vmalloc-backed mappings.
- Risks/study notes: late init assumes early init already supplied descriptor size/version; early mapping must be explicitly unmapped to free fixmap resources.
