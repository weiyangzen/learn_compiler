# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_1.0/ia_css_gc_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_1.0/ia_css_gc_param.h`
Purpose: defines GC/CE scalar param structs, GC VAMEM table layout, and gamma table size macros. Important symbols: `SH_CSS_ISP_GC_TABLE_SIZE`, `GAMMA_OUTPUT_MAX_VAL`, `sh_css_isp_gc_params`, `sh_css_isp_ce_params`, `sh_css_isp_gc_vamem_params`. Dependencies: VAMEM version selection via `IS_VAMEM_VERSION_*`, `ia_css_gc_types.h`. Integration/risk: build-time VAMEM version must be defined or compilation fails. Study: another example of pipe-generation compatibility hacks around VAMEM types.
