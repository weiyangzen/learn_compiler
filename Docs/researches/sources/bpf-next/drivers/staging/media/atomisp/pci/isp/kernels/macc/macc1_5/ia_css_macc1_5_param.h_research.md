# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/macc/macc1_5/ia_css_macc1_5_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/macc/macc1_5/ia_css_macc1_5_param.h`
Purpose: MACC1.5 ISP param and VMEM layout. Important symbols: `struct sh_css_isp_macc1_5_params`, `struct sh_css_isp_macc1_5_vmem_params`. Dependencies: `vmem.h`, `ia_css_macc1_5_types.h`. Integration/risk: VMEM array dimensions are `IA_CSS_MACC_NUM_COEFS * ISP_NWAY`, and the encoder writes by lane/block order, not simple sequential order. Study: scalar `exp` is stored separately from the matrix table.
