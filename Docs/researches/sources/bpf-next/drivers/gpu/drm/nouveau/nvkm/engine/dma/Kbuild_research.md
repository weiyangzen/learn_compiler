# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/Kbuild

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/Kbuild`
Build manifest for the DMA engine and its per-generation/user-object implementations. It shows the engine is split between core object plumbing (`base.o`, `user.o`) and chipset-specific object constructors/binders (`usernv04.o`, `usergv100.o`, etc.), which is useful for locating ABI-relevant behavior. Risk/study note: no logic here, but it reveals supported architecture families and separation of kernel-engine vs userspace class code.
