# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/Kbuild

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/Kbuild`
Purpose: top-level NVKM build aggregator. Important symbols/config: `include` lines for `core`, `nvfw`, `falcon`, `subdev`, and `engine` subtrees. Dependencies/integration: defines NVKM as a composition of large subsystem Kbuild fragments. Risks/study notes: ordering may matter for object lists but no per-file logic exists here.
