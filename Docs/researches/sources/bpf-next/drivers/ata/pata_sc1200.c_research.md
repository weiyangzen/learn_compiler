# Research: sources/bpf-next/drivers/ata/pata_sc1200.c

Source group: `group-001049-c6fad1bb4b6d`
Grouped report: `Docs/researches/groups/group-001049-c6fad1bb4b6d_research.md`

## `sources/bpf-next/drivers/ata/pata_sc1200.c`
- Purpose: libata PCI PATA driver for NS/AMD SC1200; programs chipset-specific PIO/DMA timings and works around shared DMA mode state.
- Key symbols/config: `sc1200_clock()` reads legacy I/O ports `0x903C/0x903D/0x901E` to infer 33/48/66 MHz; `sc1200_set_piomode()` and `sc1200_set_dmamode()` write PCI config timing words at `0x40 + 0x10 * port`; `sc1200_qc_issue()` reloads DMA timings when switching between master/slave with different UDMA/MWDMA class; `sc1200_qc_defer()` serializes both channels.
- Dependencies/integration: built on `ata_bmdma_port_ops`, `ata_pci_bmdma_init_one()`, and libata queue/defer hooks; host template uses `LIBATA_DUMB_MAX_PRD`, matching the comment that custom DMA cleanup is still missing.
- Risks/study notes: timing tables are hard-coded and selected from chipset clock plus format bit; use of direct `inb/inw` “magic registers” is highly hardware-specific; comments explicitly note unfinished mode filtering and DMA cleanup, so error paths and mixed-mode behavior deserve scrutiny.
