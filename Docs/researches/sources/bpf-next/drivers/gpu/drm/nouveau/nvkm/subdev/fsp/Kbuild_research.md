# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fsp/Kbuild

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fsp/Kbuild`
- Purpose: build manifest for the FSP subdevice.
- Important symbols/configuration: compiles `base.o`, `gh100.o`, `gb100.o`, and `gb202.o` into `nvkm-y`.
- Dependencies/integration: determines which FSP backends exist in this tree.
- Risks/study notes: 2025 copyright suggests this is a recent addition relative to older Nouveau code nearby.
