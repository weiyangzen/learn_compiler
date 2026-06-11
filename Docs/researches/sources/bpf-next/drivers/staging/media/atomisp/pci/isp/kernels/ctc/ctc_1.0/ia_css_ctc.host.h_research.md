# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc_1.0/ia_css_ctc.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc_1.0/ia_css_ctc.host.h`
Purpose: declarations for base CTC defaults, VAMEM encoding, and debug. Important symbols: `default_ctc_config`, `ia_css_ctc_vamem_encode`, `ia_css_ctc_debug_dtrace`. Dependencies: `sh_css_params.h`, `ia_css_ctc_param.h`, `ia_css_ctc_table.host.h`. Integration/risk: no direct runtime param encoder here; only LUT handling is exposed. Study: later CTC variants include this header for shared constants/param types.
