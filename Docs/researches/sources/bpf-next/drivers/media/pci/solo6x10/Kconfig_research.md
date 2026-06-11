# Research: sources/bpf-next/drivers/media/pci/solo6x10/Kconfig

Source group: `group-002174-f626a3d9b827`
Grouped report: `Docs/researches/groups/group-002174-f626a3d9b827_research.md`

## `sources/bpf-next/drivers/media/pci/solo6x10/Kconfig`
- Purpose: kernel build option for SOLO6010/SOLO6110 capture cards.
- Important symbols/configuration:
  - `config VIDEO_SOLO6X10` depends on `PCI`, `VIDEO_DEV`, `SND`, `I2C`.
  - Selects videobuf2 DMA backends, G.723 audio support pieces, bitreverse, and font support.
  - Help text identifies Bluecherry/Softlogic PCIe/Mini-PCI H.264 and MPEG-4 boards.
- Integration role:
  - Signals this is a combined video/audio/multi-function capture driver, not just DVB.
- Study notes:
  - Selected `FONT_8x16` matches OSD text rendering in `solo6x10-enc.c`.
