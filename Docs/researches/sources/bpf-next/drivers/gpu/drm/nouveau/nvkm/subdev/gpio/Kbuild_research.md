# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gpio/Kbuild

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gpio/Kbuild`
- Purpose: build manifest for GPIO implementations.
- Important symbols/configuration: builds `base.o` plus `nv10.o`, `nv50.o`, `g94.o`, `gf119.o`, `gk104.o`, and `ga102.o`.
- Dependencies/integration: declares the supported GPIO generations in this subset.
- Risks/study notes: none beyond build selection.
