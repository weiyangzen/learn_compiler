# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/usernv04.c

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/usernv04.c`
NV04 DMA object implementation: supports “clone” VM objects by wrapping page-table state on nv04 MMU, otherwise binds a 16-byte object with legacy flags and offset/adjust packing. It force-converts VM targets to PCI/RW semantics on this generation and encodes target/access into `flags0/flags2`. Dependencies include MMU/VMM internals and GPU object helpers. Risks are high relative to later files because of clone mode, page-table peeking, and legacy packed hardware format.
