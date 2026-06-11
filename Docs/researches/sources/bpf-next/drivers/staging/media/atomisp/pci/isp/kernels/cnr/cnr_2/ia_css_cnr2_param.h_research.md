# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/cnr/cnr_2/ia_css_cnr2_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/cnr/cnr_2/ia_css_cnr2_param.h`
Purpose: defines ISP parameter memory layout for CNR2. Important symbols: `struct sh_css_isp_cnr_params` with coring and directional sensitivity gains. Dependencies: `type_support.h`. Integration/risk: matches the public config 1:1, so host encoding is a raw copy. Study: vertical and horizontal sensitivity terms are split per Y/U/V channel.
