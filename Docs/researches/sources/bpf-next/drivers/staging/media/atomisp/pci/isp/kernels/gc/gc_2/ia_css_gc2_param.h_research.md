# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_2/ia_css_gc2_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_2/ia_css_gc2_param.h`
Purpose: extends GC1 params with RGB gamma VAMEM table layout. Important symbols: `SH_CSS_ISP_RGB_GAMMA_TABLE_SIZE`, `struct sh_css_isp_rgb_gamma_vamem_params`. Dependencies: `ia_css_gc2_types.h`, GC1 param header, CSC param header, VAMEM version macros. Integration/risk: build depends on chosen VAMEM version just like GC1. Study: no new scalar params are introduced; only RGB gamma table storage is added.
