# Research: sources/bpf-next/drivers/ata/pata_cs5520.c

Source group: `group-001046-fd23f97d7a22`
Grouped report: `Docs/researches/groups/group-001046-fd23f97d7a22_research.md`

## `sources/bpf-next/drivers/ata/pata_cs5520.c`
- Purpose/integration: Experimental libata driver for Cyrix CS5510/CS5520, reflecting hardware that bus-masters while the drive itself stays in PIO mode, so the driver only tunes PIO timings and uses “dumb” BMDMA prep.
- Key symbols/config: `cs5520_pio_clocks[]` feeds `cs5520_set_timings()` which writes command/read/write timing bytes in PCI config space; probe manually maps legacy primary/secondary command/control ports plus BMDMA BAR2, enables DMA mode if BIOS disabled it, and requests IRQ14/15 per port.
- Risks/study notes: the comments explicitly call the driver experimental and note protocol mismatches between apparent DMA support and real drive programming; there is no `set_dmamode()` despite BMDMA ops; suspend/resume is custom because the chip is not treated as a pure ATA function.
