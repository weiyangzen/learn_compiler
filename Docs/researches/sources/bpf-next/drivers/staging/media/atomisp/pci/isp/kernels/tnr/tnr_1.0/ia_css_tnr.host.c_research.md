# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/tnr/tnr_1.0/ia_css_tnr.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/tnr/tnr_1.0/ia_css_tnr.host.c`
Purpose: encodes classic TNR scalar params, configures TNR reference-frame DMA layout, and initializes buffer rotation state. Important symbols: `default_tnr_config`, `ia_css_tnr_encode`, `ia_css_tnr_config`, `ia_css_tnr_configure`, `ia_css_init_tnr_state`. Dependencies: fixed-point helpers, frame/binary APIs, DMA config, `NUM_VIDEO_TNR_FRAMES`. Integration/risk: config assumes every frame pointer in `tnr_frames[]` is valid when filling addresses; divisibility and double-buffer assumptions are assert-guarded. Study: this is the temporal-NR counterpart to `ref` but for YUYV temporal frames.
