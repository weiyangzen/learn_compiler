# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fuse/priv.h

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fuse/priv.h`
- Purpose: private fuse ABI.
- Important symbols: `struct nvkm_fuse_func { u32 (*read)(...) }`, `nvkm_fuse_new_()` declaration, and `nvkm_fuse()` container helper.
- Dependencies/integration: shared by all fuse implementations.
- Risks/study notes: very small interface; all policy is backend-specific.
