# Research: sources/bpf-next/drivers/media/common/saa7146/Kconfig

Source group: `group-002101-0ee8eb8c0928`
Grouped report: `Docs/researches/groups/group-002101-0ee8eb8c0928_research.md`

## `sources/bpf-next/drivers/media/common/saa7146/Kconfig`
- Purpose: build-time configuration for generic SAA7146 core and optional video/VBI layer.
- Important symbols: `VIDEO_SAA7146` depends on `I2C && PCI`; `VIDEO_SAA7146_VV` depends on `VIDEO_DEV`, selects `VIDEOBUF2_DMA_SG` and `VIDEO_SAA7146`.
- Dependencies: Linux Kconfig symbol graph.
- Integration role: splits pure core/I2C support from higher-level V4L2 capture support.
- Risks: enabling `VIDEO_SAA7146_VV` implicitly pulls in the core; no user-facing prompt strings here, so these are usually selected by board drivers.
- Study notes: `VIDEOBUF2_DMA_SG` selection explains later reliance on `vb2_dma_sg_*` helpers.
