# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fuse/base.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fuse/base.c`
- Purpose: generic fuse subdevice wrapper.
- Important symbols: `nvkm_fuse_read()` dispatches to `fuse->func->read`; `nvkm_fuse_new_()` allocates the object, stores ops, and initializes the spinlock used by some backends.
- Dependencies/integration: common base for NV50/GF100/GM107 readers.
- Risks/study notes: no validation beyond op presence.
