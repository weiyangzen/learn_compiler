# Research: sources/bpf-next/include/linux/platform_data/media/mmp-camera.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/media/mmp-camera.h`
Purpose: Marvell MMP camera platform configuration. Key symbols: `enum dphy3_algo`, `struct mmp_camera_platform_data` with V4L2 bus type, MCLK source/divider, DPHY tuning array, and lane counts. Depends on `v4l2-mediabus.h`; integration role is selecting DVP vs MIPI CSI configuration for the controller. Risks/study: lane and DPHY fields are tightly hardware-specific; lane `0` meaning DVP mode is a key study note.
