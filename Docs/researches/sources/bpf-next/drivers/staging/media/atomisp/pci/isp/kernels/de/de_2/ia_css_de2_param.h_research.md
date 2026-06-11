# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/de/de_2/ia_css_de2_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/de/de_2/ia_css_de2_param.h`
Purpose: defines DE2-specific ISP params while explicitly reusing DE1 param header. Important symbols: include of `../de_1.0/ia_css_de_param.h`, `struct sh_css_isp_ecd_params`. Dependencies: `type_support.h`. Integration/risk: shared inclusion suggests both DE1 and DE2 may coexist in generated parameter sets. Study: DE2 params are separate from the reused DE1 struct despite the comment “Reuse DE1 params and extend them.”
