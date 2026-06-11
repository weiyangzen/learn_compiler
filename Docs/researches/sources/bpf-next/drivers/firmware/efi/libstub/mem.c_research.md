# Research: sources/bpf-next/drivers/firmware/efi/libstub/mem.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/mem.c`
- Purpose: EFI memory-map retrieval and page-allocation/free helpers for the stub.
- Important symbols/config: `efi_get_memory_map()`, `efi_allocate_pages()`, `efi_free()`, `efi_low_alloc_above()`.
- Dependencies: boot services `get_memory_map`, `allocate_pool`, `allocate_pages`, `free_pages`; config-table installation for boot memmap; soft-reserve policy.
- Integration role: foundational allocator layer used by initrd loading, FDT allocation, relocation, random allocation, and EBS sequencing.
- Risks/study notes: `efi_get_memory_map()` optionally installs a config table before final `get_memory_map()` because table installation itself may perturb the map; low allocation skips hot-pluggable and soft-reserved memory.
