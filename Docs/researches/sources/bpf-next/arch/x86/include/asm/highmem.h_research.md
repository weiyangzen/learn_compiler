# Research: sources/bpf-next/arch/x86/include/asm/highmem.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/highmem.h`
Defines x86 highmem/pkmap address math and post-map/unmap hooks for local kmap mappings. It links highmem with fixmap, TLB flushing, and lazy MMU mode; the main study point is how boot-time temp fixmaps and permanent pkmap/vmalloc regions share top-of-address-space layout.
