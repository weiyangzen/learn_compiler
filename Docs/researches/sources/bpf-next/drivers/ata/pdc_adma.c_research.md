# Research: sources/bpf-next/drivers/ata/pdc_adma.c

Source group: `group-001049-c6fad1bb4b6d`
Grouped report: `Docs/researches/groups/group-001049-c6fad1bb4b6d_research.md`

## `sources/bpf-next/drivers/ata/pdc_adma.c`
- Purpose: Pacific Digital ADMA driver implementing packet-based DMA for ATA disks while forcing PIO for unsupported protocols, especially ATAPI.
- Key symbols/config: ADMA register model uses BAR4 MMIO; `struct adma_port_priv` stores a coherent command packet buffer; `adma_qc_prep()` builds a CPB plus PRD chain manually in `pp->pkt`; `adma_qc_issue()` chooses ADMA packet vs MMIO taskfile path; interrupt handling is split into `adma_intr_pkt()` and `adma_intr_mmio()`.
- Dependencies/integration: inherits from `ata_sff_port_ops` rather than BMDMA ops; custom engine reset/reinit, SCR-like register access through direct MMIO, and explicit DMA-engine programming replace generic libata DMA helpers.
- Risks/study notes: `adma_check_atapi_dma()` hard-disables ATAPI DMA; PRD lengths are stored shifted by 3 in the packet format, so alignment assumptions matter; state transitions (`idle/pkt/mmio`) are central to interrupt correctness.
