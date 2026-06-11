# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc1_5/ia_css_ctc1_5.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc1_5/ia_css_ctc1_5.host.c`
Purpose: encodes polygonal Color Tone Control 1.5 and computes per-segment gradients with shift scaling. Important symbols: `ctc_gradient`, `ia_css_ctc_encode`; gradients populate `dydx*` and `*_shift`. Dependencies: shared CTC constants from `ctc_1.0`, `SH_CSS_BAYER_MAXVAL`, debug/assert support. Integration/risk: `ctc_gradient` returns early on `dx == 0` after logging but leaves outputs untouched, so invalid input can produce partially initialized params in non-assert builds. Study: understand the search for `sft` as a fixed-point fitting step, not a direct slope.
