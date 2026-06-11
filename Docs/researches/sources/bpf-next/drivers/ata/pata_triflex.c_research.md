# Research: sources/bpf-next/drivers/ata/pata_triflex.c

Source group: `group-001049-c6fad1bb4b6d`
Grouped report: `Docs/researches/groups/group-001049-c6fad1bb4b6d_research.md`

## `sources/bpf-next/drivers/ata/pata_triflex.c`
- Purpose: Compaq TriFlex PATA driver for controllers whose per-device timings must be actively switched between PIO and DMA use.
- Key symbols/config: `triflex_load_timing()` maps transfer mode constants directly to 16-bit timing values stored in config dwords `0x70/0x74`; `triflex_bmdma_start()` loads DMA timing just before transfer, `triflex_bmdma_stop()` restores PIO timing; `triflex_prereset()` checks per-port enable bits at config `0x80`.
- Dependencies/integration: small libata BMDMA driver using only `PIO4` and `MWDMA2`; initialization is fully delegated to `ata_pci_bmdma_init_one()`.
- Risks/study notes: undocumented hardware, no UDMA support, and timing switch correctness depends on DMA start/stop sequencing; invalid mode values hit `BUG()`.
