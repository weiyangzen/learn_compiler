# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_1.0/ia_css_gc.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_1.0/ia_css_gc.host.c`
Purpose: encodes gamma-correction gains, chroma-enhancement levels, and gamma VAMEM tables; provides defaults and debug. Important symbols: `default_gc_config`, `default_ce_config`, `ia_css_gc_encode`, `ia_css_ce_encode`, `ia_css_gc_vamem_encode`. Dependencies: fixed-point helpers, `ia_css_gamma_table`, debug. Integration/risk: VAMEM encode is raw memcpy; gain values are fitted to `IA_CSS_GAMMA_GAIN_K_SHIFT` without explicit bounds checks. Study: GC1 covers YUV gamma plus separate CE block, unlike GC2 which handles RGB gamma and CSC.
