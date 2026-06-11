# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/dp/dp_1.0/ia_css_dp.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/dp/dp_1.0/ia_css_dp.host.c`
Purpose: encodes defect-pixel correction thresholds and cross-channel gain ratios, with defaults/debug/state reset. Important symbols: `default_dp_config`, `default_dp_10bpp_config`, `ia_css_dp_encode`, `ia_css_dp_dump`, `ia_css_init_dp_state`. Dependencies: fixed-point helpers, Bayer constants, debug support. Integration/risk: ratio terms divide by `r`, `b`, `gr`, `gb` without guards; defaults avoid zero, but invalid custom configs can fault or miscompute outside assert coverage. Study: two defaults exist because DPC-before-OBC/NORM on 10bpp paths needs different threshold tuning.
