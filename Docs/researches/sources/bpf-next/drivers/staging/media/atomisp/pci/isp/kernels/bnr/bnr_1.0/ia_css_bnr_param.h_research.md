# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnr/bnr_1.0/ia_css_bnr_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnr/bnr_1.0/ia_css_bnr_param.h`
Purpose: ISP parameter struct for legacy BNR. Important symbols: `struct sh_css_isp_bnr_params` with gains, thresholds, and clip. Dependencies: `type_support.h`. Integration/risk: compact fixed layout used by `ia_css_bnr_encode`; any field-size drift would break host/ISP agreement. Study: compare with the encoder to see which values are derived vs copied.
