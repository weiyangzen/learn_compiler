# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/tdf/tdf_1.0/ia_css_tdf.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/tdf/tdf_1.0/ia_css_tdf.host.c`
Purpose: encodes TDF scalar params plus VMEM threshold tables and a fixed 8x8 pyramid kernel. Important symbols: static `g_pyramid`, `ia_css_tdf_vmem_encode`, `ia_css_tdf_encode`, stub `ia_css_tdf_debug_dtrace`. Dependencies: `ia_css_tdf.host.h`, debug header. Integration/risk: VMEM encode assumes `ISP_VEC_NELEMS` covers exactly 64 entries; `rad_x_origin`/`rad_y_origin` exist in public config but are not encoded into DMEM/VMEM here, implying unused or handled elsewhere. Study: this is a mixed constant-plus-config programming stage.
