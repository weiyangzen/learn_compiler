# Research: sources/bpf-next/include/xen/arm/swiotlb-xen.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/xen/arm/swiotlb-xen.h`
Single-purpose detection helper for whether Xen SWIOTLB DMA ops should be used on ARM, based on domain presence and direct-mapping features. Integration is through higher-level DMA setup; risk is policy encoded in feature combinations, so behavior changes if Xen feature semantics change.
