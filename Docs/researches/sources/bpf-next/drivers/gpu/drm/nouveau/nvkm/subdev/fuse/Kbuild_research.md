# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fuse/Kbuild

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fuse/Kbuild`
- Purpose: build manifest for fuse subdevice implementations.
- Important symbols/configuration: builds `base.o`, `nv50.o`, `gf100.o`, and `gm107.o`.
- Dependencies/integration: controls which chipset fuse readers are available.
- Risks/study notes: no policy logic here.
