# Research: sources/bpf-next/drivers/media/pci/netup_unidvb/netup_unidvb.h

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/netup_unidvb/netup_unidvb.h`
- **Purpose/integration:** Primary shared header for the NetUP Universal DVB driver. It defines device identity/version constants, IRQ register offsets and bit meanings, hardware revisions, and the main per-subsystem state objects for DMA, I2C, CI, SPI integration, and the root `netup_unidvb_dev`.
- **Risks/study notes:** This header shows the driver architecture even without the `.c` files: dual frontends, two DMA engines, two I2C buses, two CI slots, and a dedicated workqueue. Register structs such as `netup_dma_regs` / `netup_i2c_regs` are only forward-declared here, so the next study step is the matching implementation files for actual register layout and flow.
