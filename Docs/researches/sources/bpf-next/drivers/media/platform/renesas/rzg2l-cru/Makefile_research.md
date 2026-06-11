# Research: sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/Makefile

Source group: `group-002203-94bf06f6a6f9`
Grouped report: `Docs/researches/groups/group-002203-94bf06f6a6f9_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/Makefile`
- Purpose: object composition for the RZ/G2L media drivers.
- Important symbols: `obj-$(CONFIG_VIDEO_RZG2L_CSI2) += rzg2l-csi2.o`; `rzg2l-cru-objs = rzg2l-core.o rzg2l-ip.o rzg2l-video.o`.
- Integration role: CRU is a multi-object module split into core probing/media graph, IP subdevice, and video/DMA logic; CSI-2 is a standalone module.
- Study notes: file split mirrors architectural layers, so follow the same order when reading.
