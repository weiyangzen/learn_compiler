# Research: sources/bpf-next/arch/x86/platform/efi/memmap.c

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/platform/efi/memmap.c`
- Purpose: EFI memory-map allocation, replacement, and entry-splitting helpers shared by x86 EFI code.
- Important symbols: `efi_memmap_alloc()`, `efi_memmap_install()`, `efi_memmap_split_count()`, and `efi_memmap_insert()`.
- Dependencies/config: memblock for early allocation, normal pages for late allocation, `efi.memmap` metadata, and EFI page-size alignment rules.
- Integration role: utility layer for safely growing or rewriting EFI memmaps, including attribute insertion over subranges.
- Risks/study notes: `efi_memmap_insert()` assumes the caller sized the destination buffer correctly, typically via `efi_memmap_split_count()`. Region splitting operates in EFI page units, so unaligned ranges are rejected/warned.
