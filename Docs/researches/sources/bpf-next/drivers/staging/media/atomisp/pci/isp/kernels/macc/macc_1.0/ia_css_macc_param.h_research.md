# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/macc/macc_1.0/ia_css_macc_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/macc/macc_1.0/ia_css_macc_param.h`
Purpose: ISP scalar param for MACC exponent. Important symbols: `struct sh_css_isp_macc_params { s32 exp; }`. Dependencies: `type_support.h`. Integration/risk: only scalar state lives here; matrix table ABI is separate. Study: host encode is trivial.
