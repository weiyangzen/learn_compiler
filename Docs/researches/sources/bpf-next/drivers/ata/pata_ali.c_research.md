# Research: sources/bpf-next/drivers/ata/pata_ali.c

Source group: `group-001046-fd23f97d7a22`
Grouped report: `Docs/researches/groups/group-001046-fd23f97d7a22_research.md`

## `sources/bpf-next/drivers/ata/pata_ali.c`
- Purpose/integration: Revision-aware libata PCI driver for ALi/ULi M5228/M5229 PATA controllers, selecting different `ata_port_operations` and masks based on chipset revision and ISA bridge state.
- Key symbols/config: global `ali_isa_bridge` feeds chipset fixups and post-reset tri-state handling; `ali_atapi_dma` module parameter defaults to off; helpers like `ali_program_modes()`, `ali_fifo_control()`, `ali_set_piomode()/set_dmamode()` write PCI config timing registers, while DMI/subsystem overrides force short-40-wire cable treatment.
- Risks/study notes: many revision branches and magic config offsets make resume/init symmetry important; ATAPI DMA is intentionally suppressed for reliability; older revisions clamp sectors to 255 and may need paired-northbridge logic to unlock UDMA.
