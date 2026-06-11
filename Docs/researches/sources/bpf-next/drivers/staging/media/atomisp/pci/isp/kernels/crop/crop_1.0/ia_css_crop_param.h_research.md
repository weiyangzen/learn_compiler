# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/crop/crop_1.0/ia_css_crop_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/crop/crop_1.0/ia_css_crop_param.h`
Purpose: defines crop ISP config and runtime params. Important symbols: `sh_css_isp_crop_isp_config` with `width_a_over_b` and `dma_port_config`, `sh_css_isp_crop_isp_params` with `crop_pos`. Dependencies: `dma.h`, `sh_css_internal.h` for `sh_css_crop_pos`. Integration/risk: config struct captures DMA shape; param struct carries only crop coordinates. Study: host code populates the former from frame info and the latter from public crop config.
