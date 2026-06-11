# Research: sources/bpf-next/arch/powerpc/mm/kasan/init_book3s_64.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/kasan/init_book3s_64.c`
- Purpose: KASAN initialization for 64-bit Book3S radix systems.
- Important symbols/config: `kasan_init_phys_region()`, `kasan_init()`, with hard requirement on `early_radix_enabled()`.
- Dependencies/integration: uses `map_kernel_page()` for per-page shadow mapping, builds early shadow tables over iomap/vmemmap space, and flips the early zero shadow page to read-only.
- Risks: KASAN simply declines to enable on non-radix boots. The file relies on radix virtual layout constants (`RADIX_VMALLOC_END`, `RADIX_VMEMMAP_END`).
- Study notes: much smaller than other KASAN init files because radix already supplies convenient page-table mapping primitives.
