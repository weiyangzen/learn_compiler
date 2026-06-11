# Research: sources/bpf-next/arch/powerpc/include/asm/swiotlb.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/swiotlb.h`
- PPC SWIOTLB glue header.
- It exports `ppc_swiotlb_enable`, `ppc_swiotlb_flags`, and conditionally declares `swiotlb_detect_4g()` with a stub when `CONFIG_SWIOTLB` is off.
- Integration role is DMA/IOMMU setup, especially deciding when a 4G-limited bounce buffer is needed.
- Study note: this header exposes policy state but not semantics of the flags; implementation code must define those.
