# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvjpg.c

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvjpg.c`
- Purpose: r535 NVJPG engine allocator wrapper.
- Important symbols: `r535_nvjpg_alloc`, `r535_nvjpg`.
- Dependencies: RM alloc helpers plus `NV_NVJPG_ALLOCATION_PARAMETERS`.
- Integration role: provides RM-side object construction for NVJPG engines.
- Risks: same thin-ABI-wrapper concerns as NVDEC/NVENC; no policy beyond `size` and `engineInstance`.
- Study notes: useful as a template for additional engine allocators.
