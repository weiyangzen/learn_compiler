# Research: sources/bpf-next/include/xen/swiotlb-xen.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/swiotlb-xen.h`
- Purpose: Linux Xen DMA/SWIOTLB interface declarations.
- Important symbols: `xen_dma_sync_for_cpu`, `xen_dma_sync_for_device`, and exported `xen_swiotlb_dma_ops`.
- Dependencies/integration: includes generic Linux SWIOTLB and arch Xen SWIOTLB headers; used where Xen-specific DMA map ops are installed.
- Risks: no inline guards here; callers need matching config/runtime setup elsewhere.
- Study notes: this header is thin but points to the DMA abstraction boundary for Xen guests.
