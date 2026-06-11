# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/isys_dma_public.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/isys_dma_public.h`
Specialized DMA API for the ISYS 2401 block: register load/store and max-burst control. It is narrower than the generic DMA API and uses `isys2401_dma_ID_t`. Study note: this is hardware-generation-specific surface, so portability is intentionally limited.
