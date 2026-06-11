# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/base.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/base.c`
**Purpose:** Core FB-subdevice lifecycle and shared services. **Key symbols/config:** Implements tile wrapper calls, BIOS RAM-type detection via `nvbios_M0203Em()`, compression-tag allocator setup in `nvkm_fb_oneinit()`, VPR unlock flow in `nvkm_fb_mem_unlock()`, and constructor/destructor plumbing including DMA-mapped sysmem flush pages. **Dependencies/integration:** Centralizes calls into `nvkm_fb_func` hooks, RAM objects, MM allocators, BIOS parsers, GR/MPEG retile notifications, falcon firmware cleanup, and device options like `NvFbBigPage`. **Risks/study notes:** Cleanup paths are subtle because tile state, MM allocators, RAM instances, firmware, and DMA mappings must all stay paired; unsupported `vidmem.size` falls through to `WARN_ON(1)`.
