# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/tnr/tnr3/ia_css_tnr3_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/tnr/tnr3/ia_css_tnr3_types.h`
Purpose: public config type for TNR3 only; no host encoder is shown in this subset. Important symbols: `TNR3_NUM_SEGMENTS`, `struct ia_css_tnr3_kernel_config`. Dependencies: none. Integration/risk: since only the type is visible, do not infer host packing or active use. Study: config is piecewise-linear per plane with knee points, max feedback, rounding adjust, and reference-buffer select.
