# Research: sources/bpf-next/drivers/ata/pata_sch.c

Source group: `group-001049-c6fad1bb4b6d`
Grouped report: `Docs/researches/groups/group-001049-c6fad1bb4b6d_research.md`

## `sources/bpf-next/drivers/ata/pata_sch.c`
- Purpose: minimal libata PCI driver for Intel SCH PATA controllers.
- Key symbols/config: timing registers `D0TIM`/`D1TIM`; masks `PM`, `MDM`, `UDM`, `PPE`, `USD`; `sch_set_piomode()` sets PIO mode and enables prefetch/posting only for `ATA_DEV_ATA`; `sch_set_dmamode()` toggles between synchronous UDMA and MWDMA fields in the same dword.
- Dependencies/integration: inherits `ata_bmdma_port_ops`, registers through `ata_pci_bmdma_init_one()`, and exposes a single `ata_port_info` with `PIO4`, `MWDMA2`, `UDMA5`.
- Risks/study notes: no custom reset/error logic, no cable detection beyond `ata_cable_unknown`, and no per-revision quirks; correctness depends on datasheet register semantics staying simple.
