# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/usergf119.c

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/usergf119.c`
GF119 DMA object implementation with a different 24-byte format: bind writes shifted start/limit values and a single `flags0`, and ctor parses `page`/`kind` or defaults based on whether the target is VM. A notable comment says PCI/VM-style objects are not fully understood and are only used for pushbuf representation on these chipsets. Dependencies mirror other DMA object files. Risk is explicit: target support is incomplete by design, so extending usage beyond current paths would need hardware-format research.
