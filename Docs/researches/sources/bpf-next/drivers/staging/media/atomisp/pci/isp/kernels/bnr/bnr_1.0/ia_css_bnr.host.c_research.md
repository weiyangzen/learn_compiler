# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnr/bnr_1.0/ia_css_bnr.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnr/bnr_1.0/ia_css_bnr.host.c`
Purpose: encodes legacy BNR parameters from a noise-reduction config into ISP values. Important symbols: `ia_css_bnr_encode`, `ia_css_bnr_dump`; uses `uDIGIT_FITTING`, `uFRACTION_BITS_FITTING`, `SH_CSS_BAYER_BITS`, `SH_CSS_BNR_GAIN_SHIFT`. Dependencies: `ia_css_nr_config` comes indirectly from YNR types, debug helpers from `ia_css_debug.h`. Integration/risk: hardcodes `threshold_width_log2 = 8`, `clip = 16384U`, and sets `gain_all` and `gain_dir` identically; those baked constants define hardware behavior and may hide tuning assumptions. Study: note this kernel consumes a generic NR config rather than a BNR-specific public struct.
