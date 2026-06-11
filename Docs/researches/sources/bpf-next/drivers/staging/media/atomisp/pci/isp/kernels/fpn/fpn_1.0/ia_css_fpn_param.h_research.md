# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/fpn/fpn_1.0/ia_css_fpn_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/fpn/fpn_1.0/ia_css_fpn_param.h`
Purpose: defines ISP params and DMA config for FPN. Important symbols: `FPN_BITS_PER_PIXEL`, `sh_css_isp_fpn_params`, `sh_css_isp_fpn_isp_config`. Dependencies: `type_support.h`, `dma.h`. Integration/risk: FPN table is assumed 16bpp regardless of original sensor depth. Study: `enabled` is stored explicitly in ISP params even though the table type also has an `enabled` field.
