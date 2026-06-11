# Research: sources/bpf-next/lib/sg_split.c

Source group: `group-003982-01f7dcbc0e72`
Grouped report: `Docs/researches/groups/group-003982-01f7dcbc0e72_research.md`

## `sources/bpf-next/lib/sg_split.c`
- Purpose: split one scatterlist into multiple smaller SG lists, preserving physical and optionally DMA-mapped segmentation.
- Important symbols: `struct sg_splitter`, `sg_calculate_split()`, `sg_split_phys()`, `sg_split_mapped()`, and exported `sg_split()`.
- Dependencies/config: relies on `sg_nents()`, `sg_next()`, `sg_dma_len()`, `sg_dma_address()`, and plain slab allocation for per-split output arrays.
- Integration role: helper for subsystems that need to partition a larger SG transaction into smaller requests without copying data.
- Risks: two-pass logic is easy to misuse mentally: first compute physical segmentation, then recompute mapped segmentation if `in_mapped_nents` is non-zero. The caller owns freeing each `out[i]`. Any mismatch between physical and DMA view can create incorrect output lengths if studied superficially.
- Study notes: the key abstraction is that each split stores its starting SG, initial skip, SG count, and truncated final length; actual copying is a replay of that plan.
