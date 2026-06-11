# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/mcp89.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/mcp89.c`
**Purpose:** MCP89 FB wrapper. **Key symbols/config:** Shares `mcp77_ram_new` but changes the trap mask to `0x089d1fff`. **Dependencies/integration:** Built on `nv50_fb_new_()`. **Risks/study notes:** Different trap mask implies different VM fault decode setup even though RAM handling is shared.
