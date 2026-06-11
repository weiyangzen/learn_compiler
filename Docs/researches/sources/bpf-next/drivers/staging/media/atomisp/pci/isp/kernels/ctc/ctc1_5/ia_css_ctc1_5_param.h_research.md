# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc1_5/ia_css_ctc1_5_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc1_5/ia_css_ctc1_5_param.h`
Purpose: defines ISP DMEM struct for CTC1.5 polygonal approximation. Important symbols: `struct sh_css_isp_ctc_params` with knee gains/points and five slope-plus-shift pairs. Dependencies: `type_support.h`, CTC1.0 param header for VAMEM context. Integration/risk: packed field list must match host encode logic exactly. Study: the five `dydx` segments map to six Y points plus implicit `x0=0` and `x5=max`.
