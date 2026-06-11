# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/Kbuild

Source group: `group-001738-06f4c6281c12`
Grouped report: `Docs/researches/groups/group-001738-06f4c6281c12_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/Kbuild`
Purpose: build manifest for the display engine sources. Important configuration: adds common display core files plus many per-generation implementations (`nv04` through `ga102`) and user-facing display object files. Dependencies/integration: this is the compilation surface for the `nvkm/engine/disp` subsystem. Risks/study notes: useful index for architecture; if a generation file is absent here it is dead to the build.
