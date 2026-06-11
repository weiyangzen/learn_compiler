# Research: sources/bpf-next/drivers/ata/pata_macio.c

Source group: `group-001047-30b1b86f58f1`
Grouped report: `Docs/researches/groups/group-001047-30b1b86f58f1_research.md`

## `sources/bpf-next/drivers/ata/pata_macio.c`
Large libata driver for Apple MacIO/PowerMac PATA controllers across multiple ASIC generations, including DBDMA support, device-tree/PPCI discovery, media-bay hotplug hooks, and per-generation timing tables.

- Important symbols: `struct pata_macio_priv` captures controller kind, OF node, optional PCI backing device, DBDMA command table, timing caches, mapped taskfile/FCR registers, and host pointer; `pata_macio_timing` tables define precomputed PIO/MWDMA/UDMA register values for each controller family.
- Timing/config: `pata_macio_invariants()` classifies controller generation from OF compatibles; `pata_macio_set_timings()` combines a device’s PIO and DMA modes into two cached timing registers; `pata_macio_apply_timings()` writes either classic or Kauai-style timing MMIO registers.
- DMA path: `pata_macio_qc_prep()` builds Apple DBDMA command chains with 64K-safe splitting; `bmdma_setup/start/stop/status` drive the DBDMA engine and handle controller-specific quirks such as KeyLargo UDMA read timing adjustment and FIFO flush behavior.
- Integration role: supports both MacIO and PCI-attached Apple ATA cells, suspend/resume, media-bay events, and custom `sdev_configure()` alignment restrictions for OHare/K2/Shasta quirks.
- Risks/study notes: this is the most architecture-specific file in the set; correctness depends on device-tree properties like `cable-type` and `AAPL,bus-id`; DBDMA table sizing is page-size-sensitive; hotplug/media-bay logic adds concurrency complexity.
