# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ipu2_io_ls/common/ia_css_common_io_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ipu2_io_ls/common/ia_css_common_io_types.h`
Purpose: defines generic IO DMA configuration struct used by Bayer and YUV444 IO kernels. Important symbols: `MAX_IO_DMA_CHANNELS`, `struct ia_css_common_io_config`. Dependencies: none. Integration/risk: all fields are plain `unsigned int`; channel array size is fixed at 3. Study: host IO config writers fill width/height/stride/ddr word geometry and optionally base address.
