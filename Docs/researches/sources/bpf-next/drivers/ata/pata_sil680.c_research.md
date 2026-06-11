# Research: sources/bpf-next/drivers/ata/pata_sil680.c

Source group: `group-001049-c6fad1bb4b6d`
Grouped report: `Docs/researches/groups/group-001049-c6fad1bb4b6d_research.md`

## `sources/bpf-next/drivers/ata/pata_sil680.c`
- Purpose: SIL680 PATA driver supporting both legacy I/O-port operation and a faster MMIO path.
- Key symbols/config: helper address mappers `sil680_selreg()`/`sil680_seldev()` compute PCI config offsets; `sil680_set_piomode()` shares taskfile timing across device pair and enables IORDY; `sil680_set_dmamode()` chooses between 100/133 MHz UDMA tables based on register `0x8A`; `sil680_sff_exec_command()` uses MMIO readback to flush posted writes; `sil680_init_chip()` forces clocking mode and seeds default timing registers.
- Dependencies/integration: inherits `ata_bmdma32_port_ops`; `sil680_init_one()` conditionally allocates a manual `ata_host` and programs `ioaddr` fields from BAR5, otherwise falls back to `ata_pci_bmdma_init_one()`.
- Risks/study notes: MMIO enablement is effectively PPC/Cell-specific via `CONFIG_PPC` and BAR presence; clock-state handling is critical because it changes advertised `udma_mask`; comments mention TODO around command FIFO/LBA28-only optimization.
