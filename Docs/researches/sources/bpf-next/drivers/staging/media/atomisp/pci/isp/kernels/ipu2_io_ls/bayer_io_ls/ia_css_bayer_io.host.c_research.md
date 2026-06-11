# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ipu2_io_ls/bayer_io_ls/ia_css_bayer_io.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ipu2_io_ls/bayer_io_ls/ia_css_bayer_io.host.c`
Purpose: configures common IO DMA descriptors for Bayer input/output memory transfers inside a binary. Important symbols: `ia_css_bayer_io_config`, use of `binary->info->mem_offsets.offsets.param->dmem.get/put`, `ia_css_common_io_config`. Dependencies: frame info, DMA config, `HIVE_ISP_DDR_WORD_BITS`, debug hooks. Integration/risk: writes directly into `binary->mem_params` by offset, so correctness depends on binary metadata; input base address is intentionally left for ISP-side setup while output base address is written here. Study: same logic is duplicated for YUV444 IO with only symbol renaming.
