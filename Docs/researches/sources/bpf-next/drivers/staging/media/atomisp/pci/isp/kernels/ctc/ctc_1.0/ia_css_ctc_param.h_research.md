# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc_1.0/ia_css_ctc_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc_1.0/ia_css_ctc_param.h`
Purpose: defines VAMEM table layout and size macros for base CTC. Important symbols: `SH_CSS_ISP_CTC_TABLE_SIZE(_LOG2)`, `struct sh_css_isp_ctc_vamem_params`. Dependencies: `system_global.h`, `ia_css_ctc_types.h`. Integration/risk: size depends on `PIPE_GENERATION` and VAMEM constants; comments note the struct really wants a `vamem_data_t` but avoids it for generator compatibility. Study: table size varies by hardware VAMEM version.
