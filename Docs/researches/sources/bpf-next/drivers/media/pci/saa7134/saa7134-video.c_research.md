# Research: sources/bpf-next/drivers/media/pci/saa7134/saa7134-video.c

Source group: `group-002173-69150f13d0d2`
Grouped report: `Docs/researches/groups/group-002173-69150f13d0d2_research.md`

## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-video.c`
Implements the saa7134 V4L2 video/radio path: pixel-format and TV-norm tables, decoder/scaler register programming, vb2 DMA queueing, ioctl/file-ops, controls, and video IRQ completion/signals. Important symbols are `formats[]`, `tvnorms[]`, `set_tvnorm()`, `saa7134_set_decoder()`, `buffer_activate()/buffer_prepare()`, `vb2_qops`, `video_ioctl_ops`, `saa7134_video_init1/2()`, and exported helpers like `saa7134_s_std()`; it depends on `saa7134.h`, register macros, V4L2/vb2/media-controller/tuner subdev calls, and integrates as the main analog capture frontend for `struct saa7134_dev`. Risks/study notes: many hardware constants are table-driven and opaque, planar YUV capture conflicts with Empress/TS DMA, DMA buffers must be page-aligned, crop/field logic is tightly coupled to scaler math, and auto-standard/SECAM fixup behavior is split between module params and runtime status bits.
