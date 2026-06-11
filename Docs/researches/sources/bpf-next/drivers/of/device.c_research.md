# Research: sources/bpf-next/drivers/of/device.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/of/device.c`
Bridge layer between generic `struct device` and OF metadata. It provides device matching (`of_match_device()`), DMA setup (`of_dma_configure_id()`), match-data retrieval, modalias/uevent generation, restricted DMA pool hookup, and device naming via translated bus addresses (`of_device_make_bus_id()`). Risks/study notes: DMA configuration can coerce a missing `dma_mask` to `coherent_dma_mask`, keeps `dma_range_map` only when valid `dma-ranges` were parsed, and treats most IOMMU errors as non-fatal except `-EPROBE_DEFER`.
