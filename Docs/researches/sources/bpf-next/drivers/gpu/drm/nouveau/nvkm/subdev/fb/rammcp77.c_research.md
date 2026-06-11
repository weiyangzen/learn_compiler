# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/rammcp77.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/rammcp77.c`
**Purpose:** RAM backend for MCP77 integrated/stolen-memory systems. **Key symbols/config:** `mcp77_ram_new()` derives stolen-memory base/size from `0x100e10/0x100e14`, reserves an extra poller page range, and marks RAM as `NVKM_RAM_TYPE_STOLEN`; `mcp77_ram_init()` programs NISO poller addresses for several clients. **Dependencies/integration:** Uses generic RAM ctor and MM heap rebuilding. **Risks/study notes:** Reserved tail sizing includes both VBIOS and poller memory, so allocator boundaries are easy to misread.
