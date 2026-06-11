# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_mmu.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_mmu.h`
Major MMU/PTE/PDE ABI header for GH100, defining generic PTE fields plus version-3 PDE, dual-PDE, and PTE layouts including apertures, PCF/cache/ATS encodings, kinds, peer IDs, address shifts, and structure sizes. It underpins page-table construction and decoding in memory-management code, depends on multiword field helpers for >64-bit objects, and carries high risk because tiny bitfield mistakes change permissions, caching, sparsity, or address selection.
