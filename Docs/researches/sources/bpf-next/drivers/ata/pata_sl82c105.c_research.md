# Research: sources/bpf-next/drivers/ata/pata_sl82c105.c

Source group: `group-001049-c6fad1bb4b6d`
Grouped report: `Docs/researches/groups/group-001049-c6fad1bb4b6d_research.md`

## `sources/bpf-next/drivers/ata/pata_sl82c105.c`
- Purpose: Winbond/SL82C105 PATA driver that works around shared PIO/DMA timing registers and a fragile DMA engine.
- Key symbols/config: `sl82c105_configure_piomode()` and `_configure_dmamode()` rewrite the same timing word at `0x44 + ...`; `sl82c105_reset_engine()` toggles test register `0x7E`; `sl82c105_bmdma_start()` and `_stop()` switch timing to DMA for transfer, reset engine, then restore PIO timing; `sl82c105_qc_defer()` serializes host-wide due to reset bug.
- Dependencies/integration: built atop `ata_bmdma_port_ops` with custom `bmdma_start/stop`, `qc_defer`, pre-reset enable-bit check, and IRQ check against PCI config register `0x40`.
- Risks/study notes: DMA availability is gated by companion bridge revision from function 0 (`sl82c105_bridge_revision()`); comments document controller errata and an assumption that every `bmdma_start()` is paired with `bmdma_stop()`.
