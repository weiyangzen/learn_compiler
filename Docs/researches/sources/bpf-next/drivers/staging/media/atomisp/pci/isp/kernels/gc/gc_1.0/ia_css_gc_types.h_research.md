# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_1.0/ia_css_gc_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_1.0/ia_css_gc_types.h`
Purpose: core types for gamma correction, CE, and shared gamma-table unions. Important symbols: `IA_CSS_GAMMA_GAIN_K_SHIFT`, gamma table size macros, `union ia_css_gc_data`, `struct ia_css_gamma_table`, `struct ia_css_gc_config`, `struct ia_css_ce_config`, `struct ia_css_macc_config`. Dependencies: `ia_css_vamem_type` imported from CTC types. Integration/risk: this header mixes unrelated GC/CE/MACC public types, so edits have broad reach. Study: `ia_css_macc_config` defined here is the generic exponent-only form reused by MACC 1.0 code.
