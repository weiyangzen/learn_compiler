# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sdis/common/ia_css_sdis_common_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sdis/common/ia_css_sdis_common_types.h`
Purpose: shared public types for DVS/SDIS grid dimensions, coefficient/projection sizing, and accelerator-style grid configs. Important symbols: `ia_css_dvs_grid_dim`, `ia_css_sdis_info`, `ia_css_dvs_grid_info`, `ia_css_dvs_stat_grid_info`, `union ia_css_dvs_grid_u`. Dependencies: `type_support.h`. Integration/risk: this header mixes classic DVS grid info with accelerator/statistics variants, so consumers must know which union member is active. Study: `ia_css_sdis_init_info` in SDIS1 fills the `ia_css_sdis_info` shape from frame sizes.
