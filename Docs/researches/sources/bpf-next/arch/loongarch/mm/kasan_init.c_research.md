# Research: sources/bpf-next/arch/loongarch/mm/kasan_init.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/mm/kasan_init.c`
- Purpose: LoongArch KASAN shadow mapping bootstrap and final initialization.
- Important symbols: `mem_to_shadow()`, `kasan_mem_to_shadow()`, `kasan_shadow_to_mem()`, the `kasan_*_offset/populate()` helpers, `clear_pgds()`, `kasan_early_init()`, and `kasan_init()`.
- Dependencies/integration: builds shadow page tables manually with `memblock`, uses early shadow page/table templates from generic KASAN, switches `PGDH`, flushes TLBs, and populates shadow for linear map, vmalloc/KFENCE, and modules.
- Risks: address-range translation is LoongArch-segment-specific and sensitive to `cpu_vabits`; file explicitly guards against `KASAN_SHADOW_END` wrapping into user space; early/final page-table none checks vary with folded levels.
- Study notes: this is self-hosting memory-management code, so sanitizer recursion and page-table state transitions are the main thing to track.
