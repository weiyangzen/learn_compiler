# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/qplane/qplane_2/ia_css_qplane_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/qplane/qplane_2/ia_css_qplane_param.h`
Purpose: ISP config struct for qplane channel. Important symbols: `struct sh_css_isp_qplane_isp_config`. Dependencies: `dma.h`. Integration/risk: includes an `input_needs_raw_binning` field that is not populated by the provided host code, implying either dead field or configuration elsewhere. Study: compare with `raw` config struct; they are structurally similar.
