# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/dma_local.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/dma_local.h`
Host-local DMA address-selection layer that aliases v2 constants and computes channel/group/device register indices. It is the bridge from logical DMA concepts to MMIO indices; the strongest visible risk is dependency on selector macros not shown here, including `_DMA_V2_SEL_RESET`, which must exist elsewhere for `DMA_RST_REG_IDX` to be valid.
