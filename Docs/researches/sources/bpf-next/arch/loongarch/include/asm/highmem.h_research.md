# Research: sources/bpf-next/arch/loongarch/include/asm/highmem.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/highmem.h`
Highmem mapping support for 32-bit/highmem configurations. It declares `pkmap_page_table`, PKMAP geometry macros, TLB flush hooks after local kmap map/unmap, and leaves `flush_cache_kmaps()` as a no-op. Integration is temporary page mapping; study it with `fixmap.h` and local TLB helpers.
