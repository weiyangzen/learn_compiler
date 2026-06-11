# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/priv.h

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/priv.h`
- Purpose: MXM private definitions.
- Important symbols: `struct nvkm_mxm` (`subdev`, `action`, `mxms`), `MXM_SANITISE_DCB`, `nvkm_mxm_new_()`.
- Dependencies: public `subdev/mxm.h`.
- Integration role: shared private state for MXM implementation files.
- Risks: `mxms` raw pointer ownership is implicit.
