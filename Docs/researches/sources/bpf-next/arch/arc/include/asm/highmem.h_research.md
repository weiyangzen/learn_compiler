# Research: sources/bpf-next/arch/arc/include/asm/highmem.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/highmem.h`
Defines ARC highmem fixmap/pkmap layout and helpers when `CONFIG_HIGHMEM` is enabled. It sets `FIXMAP_BASE`, `PKMAP_BASE`, address conversions, `arch_kmap_local_post_unmap`, and `flush_cache_kmaps()`. Integration role is temporary highmem mappings and TLB/cache maintenance. Risk: layout assumes one `PGDIR_SIZE` for fixmap/pkmap and interacts with `VMALLOC` sizing.
