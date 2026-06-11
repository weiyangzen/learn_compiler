# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/ofa.c

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/ofa.c`
- Purpose: r535 OFA engine allocator wrapper.
- Important symbols: `r535_ofa_alloc`, `r535_ofa`.
- Dependencies: RM alloc helpers and `NV_OFA_ALLOCATION_PARAMETERS`.
- Integration role: fills `rm->api->ofa->alloc`.
- Risks: minimal validation; ABI drift in the OFA struct would surface late.
- Study notes: unlike NVDEC/NVENC/NVJPG, there is no instance field to fill.
