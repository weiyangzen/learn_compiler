# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/Kbuild

Source group: `group-001737-3f28b60cd4b2`
Grouped report: `Docs/researches/groups/group-001737-3f28b60cd4b2_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/Kbuild`
- Purpose: top-level build manifest for NVKM engine objects.
- Important symbols/configuration: always builds `falcon.o` and `xtensa.o`, then includes per-engine `Kbuild` fragments for BSP, CE, cipher, device, display, DMA, FIFO, GR, video blocks, security blocks, software, VIC, and VP.
- Dependencies/integration: this is pure Kbuild composition; it controls which engine sources become part of the `nvkm-y` object list.
- Risks/study notes: inclusion order matters for object aggregation only, not runtime behavior. Any missing sub-`Kbuild` would silently drop an engine family from the build graph.
