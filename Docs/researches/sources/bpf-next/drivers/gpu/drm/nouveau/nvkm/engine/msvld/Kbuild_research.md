# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/msvld/Kbuild

Source group: `group-001744-8730e7eaa366`
Grouped report: `Docs/researches/groups/group-001744-8730e7eaa366_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/msvld/Kbuild`
Purpose/integration: build manifest for the `msvld` falcon engine. Important configuration: includes `base.o`, `g98.o`, `gt215.o`, `mcp89.o`, `gf100.o`, and `gk104.o`, so MCP89 gets an explicit wrapper here. Study note: this is the widest set among the falcon video-decode sub-engines in the prompt.
