# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmnv44.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmnv44.c`
- Purpose: NV44 compressed page-table packing backend where four logical PTEs are bit-packed across four 32-bit words, plus dummy-page support for unmapped entries.
- Important symbols: `nv44_vmm_pgt_fill()` patches subword fields for partial groups; `nv44_vmm_pgt_{pte,dma,unmap}` optimize aligned groups of four; `nv44_vmm_new()` allocates `vmm->nullp/null` dummy pages.
- Dependencies: DMA coherent allocation, timer register flush, legacy NV04 validation/new path.
- Integration role: special-case MMU format for this generation only.
- Risks: partial-group updates depend on read-modify-write of existing packed words; `while (ptes > 4)` in unmap is asymmetric with `>= 4` elsewhere and worth scrutiny; dummy-page allocation failure degrades behavior but only logs a warning.
