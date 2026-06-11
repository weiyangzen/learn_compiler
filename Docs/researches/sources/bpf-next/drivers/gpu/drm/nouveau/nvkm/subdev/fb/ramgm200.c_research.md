# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgm200.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgm200.c`
**Purpose:** GM200 RAM backend specialization with LTC-aware FBP sizing. **Key symbols/config:** `gm200_ram_probe_fbp_amount()` reads LTC topology from `0x022450`, `0x022458`, `0x021d38`, and `0x021d70+fbp*4`, then counts active LTCs with `hweight32()`. **Dependencies/integration:** Reuses GM107/GK104 higher-level logic. **Risks/study notes:** Mixed-memory math now depends on active LTC counts, not just FBP counts.
