# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sc/sc_1.0/ia_css_sc_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sc/sc_1.0/ia_css_sc_types.h`
Purpose: public shading-table and shading-setting types. Important symbols: `IA_CSS_SC_NUM_COLORS`, `enum ia_css_sc_color`, `struct ia_css_shading_table`, deprecated `struct ia_css_shading_settings`. Dependencies: none beyond shared types. Integration/risk: comments explicitly describe a legacy CSS-side conversion path that is being phased out; `enable` and `data` semantics are subtle. Study: this header is crucial for understanding whether a provided shading table is already ISP-native.
