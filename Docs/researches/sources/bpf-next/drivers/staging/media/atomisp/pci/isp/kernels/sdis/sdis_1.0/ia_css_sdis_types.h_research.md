# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sdis/sdis_1.0/ia_css_sdis_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sdis/sdis_1.0/ia_css_sdis_types.h`
Purpose: public DVS1 coefficient/statistics types. Important symbols: `IA_CSS_DVS_NUM_COEF_TYPES`, `struct ia_css_dvs_coefficients`, `struct ia_css_dvs_statistics`. Dependencies: shared SDIS common types when not pipe-generating. Integration/risk: coefficient/stat arrays are described as flat pointers sized by grid metadata; host encoders rely on that exact contract. Study: DVS1 uses 6 coefficient types, unlike DVS2’s 4 complex components.
