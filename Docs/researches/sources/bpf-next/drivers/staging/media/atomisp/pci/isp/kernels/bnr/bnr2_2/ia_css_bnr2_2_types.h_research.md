# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnr/bnr2_2/ia_css_bnr2_2_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnr/bnr2_2/ia_css_bnr2_2_types.h`
Purpose: public CSS API config for BNR2.2. Important symbols: `struct ia_css_bnr2_2_config`; comments document semantic meaning of each `s32`. Dependencies: `type_support.h`. Integration/risk: this is the user-visible knob set that the host encoder must translate losslessly into `sh_css_isp_bnr2_2_params`; no explicit range enforcement appears here. Study: field naming matches the param struct almost exactly, suggesting straightforward encode logic.
