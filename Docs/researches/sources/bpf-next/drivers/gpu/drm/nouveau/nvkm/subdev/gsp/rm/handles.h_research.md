# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/handles.h

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/handles.h`
- Purpose: fixed RM handle namespace used by GSP RM allocations.
- Important symbols: macros such as `NVKM_RM_CLIENT(id)`, `NVKM_RM_DEVICE`, `NVKM_RM_SUBDEVICE`, `NVKM_RM_DISP`, `NVKM_RM_VASPACE`, `NVKM_RM_CHAN(chid)`, and `NVKM_RM_THREED`.
- Dependencies/integration: used across client/device/channel/GR constructors.
- Risks/study notes: collisions or ABI mismatch would be severe because handles are treated as stable protocol constants.
