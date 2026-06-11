# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/output/output_1.0/ia_css_output_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/output/output_1.0/ia_css_output_param.h`
Purpose: ISP config and runtime param structs for output stage. Important symbols: `sh_css_isp_output_isp_config`, `sh_css_isp_output_params`. Dependencies: `dma.h`, `ia_css_frame_comm.h`. Integration/risk: output params are only two `u8` flip flags, while config carries frame/SP info and DMA port shape. Study: another example of splitting scalar runtime controls from binary-time IO geometry.
