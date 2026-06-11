# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/tdf/tdf_1.0/ia_css_tdf_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/tdf/tdf_1.0/ia_css_tdf_types.h`
Purpose: public TDF config type. Important symbols: `struct ia_css_tdf_config` with two 64-entry threshold tables and many scalar controls, plus radius origins. Dependencies: `type_support.h`. Integration/risk: host encode ignores the radius-origin fields in the visible code, so those parameters may currently be inert. Study: the dual threshold tables are the main VMEM-programmed content.
