# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sc/sc_1.0/ia_css_sc.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/sc/sc_1.0/ia_css_sc.host.h`
Purpose: declarations for shading-correction encode/dump and deprecated shading-setting accessors. Important symbols: `ia_css_sc_encode`, `sh_css_get_shading_settings`, `sh_css_set_shading_settings`. Dependencies: `sh_css_params.h`, `ia_css_sc_types.h`, `ia_css_sc_param.h`. Integration/risk: deprecated APIs still mutate shared ISP parameter state. Study: useful when tracing legacy driver behavior around shading-table preprocessing.
