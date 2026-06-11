# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/mcp77.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/mcp77.c`
**Purpose:** MCP77 FB wrapper. **Key symbols/config:** Uses `mcp77_ram_new` and trap mask `0x001d07ff`, with no explicit tag allocator. **Dependencies/integration:** Reuses NV50 FB infrastructure. **Risks/study notes:** Stolen-memory handling lives in the RAM backend.
