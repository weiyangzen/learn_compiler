# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/devinit/mcp89.c

Source group: `group-001747-05858d91267b`
Grouped report: `Docs/researches/groups/group-001747-05858d91267b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/devinit/mcp89.c`
MCP89-specific disable policy layered over NV50 init/post and GT215 VPLL programming. The only unique logic is which engines are turned off from `0x001540/0x00154c`, including `VIC` and `CE`.
