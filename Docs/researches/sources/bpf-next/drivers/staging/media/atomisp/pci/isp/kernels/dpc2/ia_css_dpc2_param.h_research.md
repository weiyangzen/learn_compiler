# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/dpc2/ia_css_dpc2_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/dpc2/ia_css_dpc2_param.h`
Purpose: defines DPC2 ISP params and several compile-time state-buffer dimension macros. Important symbols: `NUM_PLANES`, `MAX_FRAME_SIMDWIDTH`, buffer width/height macros, `struct ia_css_isp_dpc2_params`. Dependencies: `linux/math.h`, `type_support.h`, `vmem.h`. Integration/risk: comments say some state-size macros should move to test setup; hardcoded `MAX_FRAME_SIMDWIDTH 30` looks brittle for wider hardware or future reuse. Study: only the param struct is actively used in this file set; state macros hint at hidden kernel memory needs.
