# Research: sources/bpf-next/drivers/media/pci/cx23885/cx23885-core.c

Source group: `group-002160-3a62a137c7c1`
Grouped report: `Docs/researches/groups/group-002160-3a62a137c7c1_research.md`

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-core.c`
- Purpose: main PCI/V4L2 driver core for CX23885/887/888 bridges. Owns probe/remove, reset/shutdown, IRQ dispatch, SRAM/DMA/RISC programming, TS port setup, GPIO helpers, and cross-subsystem registration.
- Important symbols/configuration: module params `dma_reset_workaround`, `debug`, `disable_analog_video[]`, `card[]`; SRAM layouts `cx23885_sram_channels[]` vs `cx23887_sram_channels[]`; IRQ mask helpers `cx23885_irq_*`; DMA/RISC builders `cx23885_risc_*`; lifecycle `cx23885_initdev`, `cx23885_dev_setup`, `cx23885_reset`, `cx23885_finidev`.
- Dependencies: Linux PCI/DMA/interrupt APIs, videobuf2, V4L2 core/subdevs, board tables from `cx23885-cards.c`, I2C/IR/video/DVB/audio/encoder helper modules, CI helpers (`cimax2`, `altera-ci`).
- Integration role: central coordinator. Detects board/bridge, maps MMIO, configures three I2C buses, initializes analog/DVB/encoder ports, installs shared IRQ handler, and routes interrupt work to video/audio/IR/DVB/CI paths.
- Risks: many board-specific branches and magic register values; DMA reset workaround is platform heuristic based on host IOMMU PCI IDs; RISC/SRAM programming uses `BUG()`/`BUG_ON()` on unexpected states; partial init failures rely on multi-stage cleanup; buffer wakeup logic depends on 16-bit hardware counters and queue discipline.
- Study notes: track the control flow `probe -> dev_setup -> reset -> submodule register`; understand TS buffer chaining in `cx23885_buf_queue`; compare `cx23885_start_dma`/`cx23885_stop_dma`; inspect how `need_dma_reset` gates `cx23885_clear_bridge_error`.
