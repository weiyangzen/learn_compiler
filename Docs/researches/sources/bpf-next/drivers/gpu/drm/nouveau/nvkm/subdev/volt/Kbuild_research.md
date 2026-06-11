# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/Kbuild

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/Kbuild`
- Purpose: build manifest for voltage control subsystem.
- Important symbols/deps: includes common base/GPIO helpers plus per-generation backends from NV40 through GM20B.
- Integration/risk/study notes: like therm, this splits into generic policy/parsing and small hardware-specific backends.
