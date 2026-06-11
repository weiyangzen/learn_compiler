# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/Kbuild

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/Kbuild`
- Purpose: build manifest for generic and versioned GSP RM glue.
- Important symbols/configuration: builds common RM files plus GPU-family descriptors and includes `r535` and `r570` subtrees.
- Dependencies/integration: establishes that RM support is split into cross-generation helpers and version-specific implementations.
- Risks/study notes: version layering matters for understanding call paths.
