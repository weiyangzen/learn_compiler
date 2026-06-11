# Research: sources/bpf-next/drivers/media/pci/netup_unidvb/netup_unidvb_core.c

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/netup_unidvb/netup_unidvb_core.c`
- Purpose: main PCI driver for NetUP Universal Dual DVB-CI; owns PCI/MMIO/DMA setup, IRQ demux, frontend attachment, vb2 queue integration, CI/I2C/SPI initialization, and teardown.
- Important symbols/config: module param `spi_enable`; GPIO/DMA register map and bit definitions; `struct netup_dma_regs`; frontend configs for `cxd2841er`, `horus3a`, `ascot2e`, `helene`, `lnbh25`; vb2 ops (`dvb_qops`); DMA worker path (`netup_dma_interrupt()`, `netup_unidvb_ring_copy()`, `netup_unidvb_dma_worker()`).
- Dependencies/integration: depends on `netup_unidvb.h`, DVB/vb2 helpers, external frontend/tuner/LNB drivers, internal `netup_i2c_*`, `netup_spi_*`, and CI helpers. `netup_unidvb_initdev()` is the probe path; `module_pci_driver()` exposes PCI IDs for hw rev 1.3/1.4.
- Risks/study notes: interrupt dispatch is serialized with `else if`, so one ISR run handles only one reported source; `fe_name` is stack storage assigned to `fes[i]->dvb.name`, which looks lifetime-unsafe unless copied internally elsewhere; probe error unwinding is substantial and worth tracing carefully, especially around old firmware mode and optional SPI setup.
