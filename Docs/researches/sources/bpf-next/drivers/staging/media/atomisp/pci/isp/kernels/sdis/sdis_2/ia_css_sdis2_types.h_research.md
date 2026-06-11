# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sdis/sdis_2/ia_css_sdis2_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sdis/sdis_2/ia_css_sdis2_types.h`
Purpose: public DVS2 coefficient/statistics types. Important symbols: `IA_CSS_DVS2_NUM_COEF_TYPES`, `ia_css_dvs2_coef_types`, `ia_css_dvs2_coefficients`, `ia_css_dvs2_stat_types`, `ia_css_dvs2_statistics`. Dependencies: shared SDIS common types when enabled. Integration/risk: each coefficient/statistic set is four separate pointers that must all be consistent with the same grid metadata. Study: comments make it clear host-visible valid area is smaller than allocated aligned storage.
