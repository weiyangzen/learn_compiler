# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ref/ref_1.0/ia_css_ref_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ref/ref_1.0/ia_css_ref_param.h`
Purpose: public wrapper and ISP config struct for reference frames. Important symbols: `struct ia_css_ref_configuration`, `struct sh_css_isp_ref_isp_config`. Dependencies: `sh_css_defs.h`, `dma.h`, `type_support.h`. Integration/risk: Y and C addresses are stored separately per frame; frame count is fixed by `MAX_NUM_VIDEO_DELAY_FRAMES`. Study: host config fills addresses directly from frame plane offsets.
