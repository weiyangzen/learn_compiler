# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/usergv100.c

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/usergv100.c`
GV100 DMA object format: bind writes 64-bit shifted start/limit split across five dwords, and ctor derives compact boolean-ish `kind`/`page` flags plus a forced RW bit. Only VRAM/PCI/PCI_NOSNOOP targets are accepted; VM is not. Integration role is modern DMA object layout for Volta+. Risk: the argument struct reused is `gf119_dma_v0`, so ABI compatibility depends on matching field layout rather than a dedicated GV100-specific struct.
