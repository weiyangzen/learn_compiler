# Research: sources/bpf-next/drivers/staging/media/imx/Kconfig

Source group: `group-003333-17a39a797ab7`
Grouped report: `Docs/researches/groups/group-003333-17a39a797ab7_research.md`

## `sources/bpf-next/drivers/staging/media/imx/Kconfig`
Single build switch for the i.MX5/6 media stack, selecting media-controller, vb2 DMA-contig, mem2mem, and subdev APIs while depending on IPUv3 core and DMA/video support. Integration role is just feature gating for the i.MX media subtree. Study note: all i.MX objects in the matching Makefile are tied to `CONFIG_VIDEO_IMX_MEDIA`.
