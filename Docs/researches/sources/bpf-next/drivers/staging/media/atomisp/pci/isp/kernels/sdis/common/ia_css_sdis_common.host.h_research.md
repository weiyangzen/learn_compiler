# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sdis/common/ia_css_sdis_common.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sdis/common/ia_css_sdis_common.host.h`
Purpose: shared SDIS host-side sizing macros and, conditionally, ISP table structs for coefficients/projections. Important symbols: `ISP_MAX_SDIS_*` macros, `__ISP_SDIS_*` helpers, conditional `sh_css_isp_sdis_*_tbl` structs, `struct s_sdis_config`. Dependencies: many global ISP geometry macros and `VMEM_ARRAY`. Integration/risk: most content is macro-based and highly dependent on build-time constants such as `ISP_PIPE_VERSION`, `ISP_MAX_INTERNAL_WIDTH`, and `DVS2_PROJ_MARGIN`. Study: this header defines the binary-layout math used by both SDIS1 and SDIS2 encoders.
