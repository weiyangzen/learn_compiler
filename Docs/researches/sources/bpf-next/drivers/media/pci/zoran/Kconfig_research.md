# Research: sources/bpf-next/drivers/media/pci/zoran/Kconfig

Source group: `group-002177-e2e5f35a6eac`
Grouped report: `Docs/researches/groups/group-002177-e2e5f35a6eac_research.md`

## `sources/bpf-next/drivers/media/pci/zoran/Kconfig`
- Purpose: build-time configuration for the deprecated Zoran PCI MJPEG driver family and its board-specific/codec-specific options.
- Important symbols/config: `VIDEO_ZORAN` depends on `PCI`, `I2C_ALGOBIT`, `VIDEO_DEV`, `DEBUG_FS`, and excludes `ALPHA`; it selects vb2 DMA-contig and multiple decoder/encoder subdrivers based on board options; child symbols model board families (`DC30`, `BUZ`, `LML33`, `AVS6EYES`) and codec generation (`VIDEO_ZORAN_ZR36060`).
- Dependencies/integration: directly controls object inclusion in `Makefile` and `#ifdef CONFIG_VIDEO_ZORAN_*` branches inside `zoran_card.c`.
- Risks: board support is fragmented across config symbols; enabling the core without matching sub-options can compile code paths that reject runtime codec setup.
- Study notes: the file shows the driver’s historical layering: one PCI controller driver plus optional on-board codec/VFE chips and I2C subdevices.
