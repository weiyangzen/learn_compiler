# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/dma.c

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/dma.c`
Single exported helper that programs DMA max burst size by writing the device-interface info register as `max_burst_size - 1`. It sits above raw MMIO access and below policy code; study note is that the minus-one encoding is hardware-specific and silently invalid for `0`, hence the explicit assert.
