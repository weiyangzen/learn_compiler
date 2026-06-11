# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sc/sc_1.0/ia_css_sc_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sc/sc_1.0/ia_css_sc_param.h`
Purpose: shading-correction ISP param and some interpolation config metadata. Important symbols: `struct sh_css_isp_sc_params`, `SH_CSS_SC_INTERPED_GAIN_HOR_SLICE_TIMES`, `struct sh_css_isp_sc_isp_config`. Dependencies: `type_support.h`. Integration/risk: comments explain slice-count derivation from maximum grid-cell size; these constants are algorithmically meaningful, not arbitrary. Study: runtime encode only uses `gain_shift`, while the extra ISP config likely comes from other setup code not shown here.
