# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_2/ia_css_gc2_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_2/ia_css_gc2_types.h`
Purpose: public table type for ISP2 sRGB gamma. Important symbols: RGB gamma table size macros, `union ia_css_rgb_gamma_data`, `struct ia_css_rgb_gamma_table`. Dependencies: CTC types only for `ia_css_vamem_type`. Integration/risk: comments say VAMEM1 table is unused because sRGB gamma is not implemented on ISP2300. Study: only table typing lives here; scalar config is reused from CSC/GC1.
