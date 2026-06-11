# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/vfn/uvfn.c

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/vfn/uvfn.c`
- Purpose: user-facing NVKM object that maps the VFN user aperture into client space.
- Important symbols/deps: `struct nvkm_uvfn`, `nvkm_uvfn_map()`, `nvkm_uvfn_new()`.
- Integration/risk/study notes: map operation returns BAR0-based IO mapping with size from `vfn->func->user.size`. Object creation rejects any nonzero constructor args, so the ABI is intentionally minimal.
