# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ram.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ram.c`
**Purpose:** Generic VRAM allocation and `nvkm_memory` wrapper logic. **Key symbols/config:** `struct nvkm_vram` pairs `nvkm_memory` with an `nvkm_mm_node` chain; `nvkm_ram_get()` allocates VRAM from `ram->vram` respecting page size, contiguity, and front/back placement; `nvkm_ram_wrap()` wraps a pre-existing physical region; `nvkm_ram_ctor()` initializes type/size logging and the MM heap. **Dependencies/integration:** Used by every RAM backend and higher-level memory mapping code (`nvkm_vmm_map`, instobj wrapping). **Risks/study notes:** The dtor has two free paths depending on whether the node looks linked into MM state, so allocator provenance matters.
