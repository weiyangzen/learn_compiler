# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/csc/csc_1.0/ia_css_csc.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/csc/csc_1.0/ia_css_csc.host.h`
Purpose: declarations for CSC/CC encode and debug routines. Important symbols: `default_cc_config`, `ia_css_encode_cc`, `ia_css_csc_encode`, `ia_css_cc_dump`, `ia_css_cc_config_debug_dtrace`. Dependencies: `ia_css_csc_types.h`, `ia_css_csc_param.h`. Integration/risk: `ia_css_csc_debug_dtrace` is a macro alias to the CC debug routine, reinforcing that CSC and CC share the same matrix representation. Study: use this as the canonical matrix-encode API in the ISP codebase.
