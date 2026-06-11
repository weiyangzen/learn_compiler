# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/tdf/tdf_1.0/ia_css_tdf.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/tdf/tdf_1.0/ia_css_tdf.host.h`
Purpose: declarations for TDF VMEM/DMEM encode and debug. Important symbols: `ia_css_tdf_vmem_encode`, `ia_css_tdf_encode`, `ia_css_tdf_debug_dtrace`. Dependencies: `ia_css_tdf_types.h`, `ia_css_tdf_param.h`. Integration/risk: callers must invoke both encode paths for full programming. Study: debug hook currently does nothing.
