# Research: sources/bpf-next/drivers/ata/pata_cmd64x.c

Source group: `group-001046-fd23f97d7a22`
Grouped report: `Docs/researches/groups/group-001046-fd23f97d7a22_research.md`

## `sources/bpf-next/drivers/ata/pata_cmd64x.c`
- Purpose/integration: Family driver for CMD643/646/648/649 PCI PATA controllers, choosing different IRQ and UDMA behaviors per revision while using libata BMDMA for the capable parts.
- Key symbols/config: `cmd64x_set_timing()` handles PIO/MWDMA timing encoding across a non-uniform register layout; `cmd64x_set_dmamode()` layers UDMA-specific register bits on top; separate port op tables select CFR/ARTTIM23 vs MRDMODE interrupt handling and 40-wire vs cable-detect behavior; `cmd64x_fixup()` normalizes latency and MRDMODE.
- Risks/study notes: revision-specific behavior for CMD646 is dense and easy to misread; enabled-port detection can be bypassed on Mobility bridge systems because CNTRL bits are unreliable there; `cmd646r1_bmdma_stop()` suggests unresolved DMA-stop quirks.
