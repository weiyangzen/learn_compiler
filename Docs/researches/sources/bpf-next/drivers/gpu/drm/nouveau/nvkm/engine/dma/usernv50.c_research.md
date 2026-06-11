# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/usernv50.c

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/usernv50.c`
NV50 DMA object implementation, structurally similar to GF100 but with NV50-specific fields: `priv`, `part`, `comp`, and `kind` become `flags0/flags5` hardware bits. Defaults depend on whether the object targets VM vs non-VM, and ctor validates narrow ranges before encoding target/access. Dependencies are standard DMA/GPU object helpers plus NVIF unpacking. Study note: compare this with `usergf100.c` to see how compressed/tagged memory semantics evolved.
