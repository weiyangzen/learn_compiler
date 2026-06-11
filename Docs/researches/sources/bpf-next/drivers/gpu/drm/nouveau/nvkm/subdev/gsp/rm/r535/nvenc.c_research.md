# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvenc.c

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvenc.c`
- Purpose: r535 NVENC engine allocator wrapper.
- Important symbols: `r535_nvenc_alloc`, `r535_nvenc`.
- Dependencies: RM alloc helpers plus `NV_MSENC_ALLOCATION_PARAMETERS`.
- Integration role: installs the NVENC-specific `.alloc` hook in the r535 API table.
- Risks: ABI sensitivity around `engineInstance` and `size`; `prohibitMultipleInstances` is left at zero/default.
- Study notes: function is deliberately minimal; instance selection is the only generation-specific payload it sets.
