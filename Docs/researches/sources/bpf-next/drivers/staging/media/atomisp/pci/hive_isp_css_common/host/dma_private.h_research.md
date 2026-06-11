# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/dma_private.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/dma_private.h`
Raw DMA register load/store wrappers using `DMA_BASE[]` and `ia_css_device_*` accessors. It is straightforward transport code; study note is that bounds checking stops at `ID` and base validity, not register range validity.
