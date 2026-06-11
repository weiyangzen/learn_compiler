# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_cards.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_cards.c`
- **Purpose/integration:** Top-level PCI driver for Mantis DVB bridge boards. `mantis_pci_probe()` sequences PCI/MMIO setup, stream routing, I2C/MAC/DMA/DVB/IR/UART init; `mantis_irq_handler()` demuxes shared IRQ bits into CA GPIF events, UART work, DMA bottom-half work, and I2C wakeups; `mantis_pci_table[]` binds subsystem IDs to per-board `mantis_hwconfig` plus optional RC keymaps.
- **Risks/study notes:** Probe unwinding is explicit and order-sensitive. IRQ logic writes back `MANTIS_GPIF_STATUS` and `MANTIS_INT_STAT` directly, so register semantics matter. `ca = mantis->mantis_ca` is used in IRQ0 handling without a local null check. Board support is entirely table-driven, so the matching `vpXXXX_config` object is the next place to study.
