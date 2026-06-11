# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sc/sc_1.0/ia_css_sc.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sc/sc_1.0/ia_css_sc.host.c`
Purpose: encodes shading-table gain shift and exposes deprecated getters/setters for shading conversion settings. Important symbols: `ia_css_sc_encode`, `ia_css_sc_dump`, `sh_css_get_shading_settings`, `sh_css_set_shading_settings`. Dependencies: `ia_css_isp_configs.h`, `ia_css_isp_parameters`, debug/assert support. Integration/risk: encode only stores `fraction_bits`; actual shading table conversion policy lives in deprecated side-channel settings on `ia_css_isp_parameters`. Study: this file documents an architectural transition away from CSS-side shading-table conversion.
