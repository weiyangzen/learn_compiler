# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/fc/fc_1.0/ia_css_formats_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/fc/fc_1.0/ia_css_formats_types.h`
Purpose: public config for YUV output range selection. Important symbols: `struct ia_css_formats_config`. Dependencies: `type_support.h`. Integration/risk: comments encode the actual meaning of `1` vs `0`; host code does not validate to `{0,1}`. Study: one of the cleaner self-documenting API structs.
