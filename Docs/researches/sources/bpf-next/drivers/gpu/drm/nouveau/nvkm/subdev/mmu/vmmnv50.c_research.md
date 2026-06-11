# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmnv50.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmnv50.c`
- Purpose: NV50-era 64-bit VMM with block-sized PTE encoding, compression tag support, multi-engine TLB invalidation, and join-list replication to instance memory.
- Important symbols: `nv50_vmm_pgt_pte()` chooses largest aligned block size via `log2blk`; `nv50_vmm_pde()` encodes PGT type/size/aperture; `nv50_vmm_valid()` parses `if500d` args including `comp`; `nv50_vmm_join()/part()` manage `struct nvkm_vmm_join` list for all bound instances.
- Dependencies: FB RAM state (`ram->stolen`), GR TLB flush helper, LTC/compression tags, generic VMM list/mutex machinery.
- Integration role: base implementation for late pre-Fermi chips and reused by MCP77; establishes join-list model unlike later single-instance join programming.
- Risks: compression mutates entry stride via `map->next |= map->ctag`; join list is updated live from PDE callbacks and can fail mid-sync; engine-to-invalidate-ID mapping is hard-coded and partial.
