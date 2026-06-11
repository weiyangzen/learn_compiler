# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/ofa.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/ofa.c`
- Purpose: r570 OFA engine allocator implementation.
- Important symbols/config: `r570_ofa_alloc()` allocates/fills `NV_OFA_ALLOCATION_PARAMETERS`; exported as `const struct nvkm_rm_api_engine r570_ofa`.
- Dependencies: `rm/engine.h`, `nvrm/ofa.h`, and generic GSP RM alloc helpers `nvkm_gsp_rm_alloc_get()/wr()`.
- Integration role: plugs OFA object creation into the r570 RM API table in `rm.c`.
- Risks: only sets `size` and `engineInstance`; if future firmware requires `prohibitMultipleInstances` or other semantics, this wrapper will under-specify the request.
- Study notes: structurally identical to many per-engine alloc shims in this subsystem.
