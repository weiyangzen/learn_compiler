# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/dma.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/dma.h`
Compile-time wrapper for the DMA device-level interface. It pulls in `system_local.h` and `dma_local.h`, defines `STORAGE_CLASS_DMA_H/C`, and selects `dma_public.h` vs `dma_private.h` based on `__INLINE_DMA__`. Its main integration role is API shape control across SP/ISP/host builds; the main risk is that behavior depends heavily on include-path and macro configuration rather than this file itself.
