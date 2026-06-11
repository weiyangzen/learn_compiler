# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc2/ia_css_ctc2_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc2/ia_css_ctc2_param.h`
Purpose: defines VMEM and DMEM layouts for CTC2. Important symbols: `IA_CSS_CTC_COEF_SHIFT`, `ia_css_isp_ctc2_vmem_params`, `ia_css_isp_ctc2_dmem_params`. Dependencies: `vmem.h` for `VMEM_ARRAY`. Integration/risk: VMEM arrays are vector-sized and represent repeated blocks, not plain coefficient lists. Study: comments are slightly inconsistent (`y_x` comment mentions gains and `y_y` kneepoints), so trust encoder behavior over comments.
