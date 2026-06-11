# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/qplane/qplane_2/ia_css_qplane_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/qplane/qplane_2/ia_css_qplane_types.h`
Purpose: public qplane configuration wrapper. Important symbols: `struct ia_css_qplane_configuration { pipe, info; }`. Dependencies: frame public header, `sh_css_internal.h`. Integration/risk: direct dependency on `sh_css_sp_pipeline` makes this less standalone than many type headers. Study: config is minimal because most semantics come from the pipeline object.
