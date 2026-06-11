# Research: sources/bpf-next/drivers/ata/pata_hpt366.c

Source group: `group-001046-fd23f97d7a22`
Grouped report: `Docs/researches/groups/group-001046-fd23f97d7a22_research.md`

## `sources/bpf-next/drivers/ata/pata_hpt366.c`
- Purpose/integration: Libata PCI driver for HighPoint HPT366/HPT368 UDMA66 controllers, selecting register timing tables from measured PCI clock assumptions and applying per-drive mode filters.
- Key symbols/config: `struct hpt_clock` tables (`hpt366_25/33/40`) map transfer mode to a packed 32-bit timing word; `hpt366_filter()` blocks DMA/UDMA for specific ATA model strings and disables DMA entirely for ATAPI; `hpt366_set_mode()` writes timing dwords while masking feature-specific bits; host private data stores the chosen timing table.
- Risks/study notes: only revisions `<= 2` are accepted, with later chips delegated elsewhere; cable detection is per-function because each channel lives on a separate PCI function; chipset init force-enables both channels if BIOS enabled either, which is a deliberate hardware workaround.
