# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/macc/macc_1.0/ia_css_macc.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/macc/macc_1.0/ia_css_macc.host.h`
Purpose: declarations for MACC exponent encode/debug and default tables. Important symbols: `default_macc_config`, `ia_css_macc_encode`, `ia_css_macc_dump`, `ia_css_macc_debug_dtrace`. Dependencies: `sh_css_params.h`, `ia_css_macc_param.h`, `ia_css_macc_table.host.h`. Integration/risk: public config type is not declared here, so users must rely on transitive includes. Study: broader MACC behavior comes from the separate table defaults.
