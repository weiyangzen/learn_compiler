# Research: sources/bpf-next/kernel/dma/dummy.c

Source group: `group-003911-ee23bebce6b8`
Grouped report: `Docs/researches/groups/group-003911-ee23bebce6b8_research.md`

## `sources/bpf-next/kernel/dma/dummy.c`
- Purpose: sentinel `dma_map_ops` implementation that always fails DMA operations.
- Important symbols: `dma_dummy_ops` returns `DMA_MAPPING_ERROR`, `-EINVAL`, or `-ENXIO`; unmap functions `WARN_ON_ONCE(true)` because a successful map should never have happened.
- Dependencies/integration: plugged in by platforms that need a non-NULL ops table but do not support usable DMA mappings.
- Risks/study notes: runtime failures are expected behavior here; WARNing unmap paths help identify logic bugs where callers assume mappings could succeed.
