# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_cmdbuf.h

Source group: `group-001637-8db63a203b93`
Grouped report: `Docs/researches/groups/group-001637-8db63a203b93_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_cmdbuf.h`
- Purpose: public declarations for etnaviv command-buffer objects and suballocator APIs.
- Important symbols/configuration: `struct etnaviv_cmdbuf` fields `suballoc`, `suballoc_offset`, `vaddr`, `size`, `user_size`; exported suballoc/map/address helper prototypes.
- Dependencies: forward declarations of MMU and VRAM mapping types plus `dma_addr_t`.
- Integration role: shared contract used by submission, dump, flop-reset, and MMU code.
- Risks: `user_size` is mutable command write position; many callers assume it is kept aligned and bounded externally.
- Study notes: the structure is intentionally small and points back to the suballocator instead of owning memory directly.
