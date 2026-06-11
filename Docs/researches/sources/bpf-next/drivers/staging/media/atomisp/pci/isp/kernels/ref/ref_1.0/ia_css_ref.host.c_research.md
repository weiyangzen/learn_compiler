# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ref/ref_1.0/ia_css_ref.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ref/ref_1.0/ia_css_ref.host.c`
Purpose: configures temporal-reference frame addresses/geometry and initializes reference-buffer indices. Important symbols: `ia_css_ref_config`, `ia_css_ref_configure`, `ia_css_init_ref_state`. Dependencies: frame/binary APIs, DMA config, `MAX_NUM_VIDEO_DELAY_FRAMES`. Integration/risk: if no ref frame is present, config synthesizes safe defaults; address extraction assumes YUV plane offsets `y` and `u`; divisibility check still applies. Study: this is reference-frame plumbing for temporal NR/DVS-style consumers, not an algorithm tuner itself.
