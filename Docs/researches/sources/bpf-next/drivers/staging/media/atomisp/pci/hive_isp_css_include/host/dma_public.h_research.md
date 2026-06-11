# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/dma_public.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/dma_public.h`
Public host DMA register API: `dma_reg_store/load` plus `dma_set_max_burst_size`. It depends on `system_local.h` for `dma_ID_t`, `dma_connection`, and `hrt_data`, and integrates as the minimal host control surface over a DMA instance. Risks are raw register indexing and device-specific interpretation of burst sizing.
