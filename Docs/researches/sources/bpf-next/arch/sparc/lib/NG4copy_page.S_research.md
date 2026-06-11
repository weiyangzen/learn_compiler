# Research: sources/bpf-next/arch/sparc/lib/NG4copy_page.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/NG4copy_page.S`
Niagara-4 page copy primitive, heavily unrolled over 64-byte chunks with strong read prefetches and block-init MRU stores (`ASI_ST_BLKINIT_MRU_P`). It depends on `PAGE_SIZE` and visible register scheduling rather than templates, and ends with `membar #StoreLoad | #StoreStore`. Integration role is the page-copy fast path selected by `NG4patch.S`; risk is tight coupling to cache-line size and assumed page granularity.
