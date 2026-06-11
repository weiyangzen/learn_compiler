# Research: sources/bpf-next/drivers/media/platform/nvidia/tegra-vde/iommu.c

Source group: `group-002191-cf99e61c89bf`
Grouped report: `Docs/researches/groups/group-002191-cf99e61c89bf_research.md`

## `sources/bpf-next/drivers/media/platform/nvidia/tegra-vde/iommu.c`
IOMMU support for Tegra VDE buffer addressing. It implements sg-table mapping/unmapping to an IOVA domain, full domain/group setup/teardown, and reserves problematic address ranges: a static trap window `0x60000000..0x70000000` and the last page to avoid BSEV end-address wraparound. Dependencies are generic IOMMU/IOVA APIs and optional ARM DMA-IOMMU detachment logic. Integration role: it underpins the dma-buf cache when scatter-gather buffers cannot be consumed directly, and it normalizes DMA addresses into a VDE-accessible aperture. Risks/study notes: reserved ranges encode hardware quirks and are essential for safety/debugging; failures during init must unwind group/domain/cache state exactly, so the multi-stage error paths are worth careful review.
