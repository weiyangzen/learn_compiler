# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/dp/dp_1.0/ia_css_dp_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/dp/dp_1.0/ia_css_dp_param.h`
Purpose: DPC ISP parameter layout. Important symbols: `struct sh_css_isp_dp_params` with threshold, gain, and eight pairwise color coefficients. Dependencies: `type_support.h`, `bnr/bnr_1.0/ia_css_bnr_param.h` though no symbols from BNR are used here. Integration/risk: the extra BNR include looks unnecessary and increases coupling. Study: coefficients represent normalized channel-cross ratios computed by host code.
