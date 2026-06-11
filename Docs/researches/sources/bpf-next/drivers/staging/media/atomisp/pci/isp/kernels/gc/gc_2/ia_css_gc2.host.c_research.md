# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_2/ia_css_gc2.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_2/ia_css_gc2.host.c`
Purpose: programs CSC matrices for YUV<->RGB on ISP2 and copies per-channel RGB gamma tables. Important symbols: `default_yuv2rgb_cc_config`, `default_rgb2yuv_cc_config`, `ia_css_yuv2rgb_encode`, `ia_css_rgb2yuv_encode`, `ia_css_[rgb]_gamma_vamem_encode`. Dependencies: CSC host helpers, RGB gamma table types, debug. Integration/risk: all three channel gamma encoders are identical memcpy wrappers; channel distinction exists only in which table the caller passes. Study: this file leverages CSC1 encode logic rather than duplicating matrix packing.
