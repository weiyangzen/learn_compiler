# Research: sources/bpf-next/arch/csky/mm/highmem.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/mm/highmem.c`
Initializes permanent kmap/pkmap state and exports `kmap_flush_tlb`. It creates fixmap-backed PKMAP PTEs and stores `pkmap_page_table`; integration is generic highmem. The code assumes the PKMAP range can be initialized via `fixrange_init` into `swapper_pg_dir`.
