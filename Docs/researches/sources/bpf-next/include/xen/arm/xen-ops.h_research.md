# Research: sources/bpf-next/include/xen/arm/xen-ops.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/xen/arm/xen-ops.h`
Thin ARM Xen ops wrapper that selects `xen_swiotlb_dma_ops` in `xen_setup_dma_ops` when Xen and SWIOTLB detection are active. It depends on `xen/swiotlb-xen.h` and generic Xen ops; integration is device DMA initialization, with risk limited to global `dev->dma_ops` substitution.
