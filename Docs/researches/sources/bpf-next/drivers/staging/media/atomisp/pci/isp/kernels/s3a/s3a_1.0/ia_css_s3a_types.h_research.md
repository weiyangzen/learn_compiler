# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/s3a/s3a_1.0/ia_css_s3a_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/s3a/s3a_1.0/ia_css_s3a_types.h`
Purpose: public 3A grid/config/statistics types. Important symbols: `ia_css_3a_grid_info`, `ia_css_3a_config`, `ia_css_3a_output`, `ia_css_3a_statistics`, `ia_css_3a_rgby_output`. Dependencies: `ia_css_frac.h`, optional platform-specific 3A public headers. Integration/risk: has platform-conditional layout for `ia_css_3a_grid_info`, so consumers must be built with consistent platform defines. Study: comments clearly separate AE/AWB/AF meanings and the two 3A statistic versions.
