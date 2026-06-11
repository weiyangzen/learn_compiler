# Research: sources/bpf-next/drivers/scsi/lasi700.c

Source group: `group-003216-3ea638df0d57`
Grouped report: `Docs/researches/groups/group-003216-3ea638df0d57_research.md`

## `sources/bpf-next/drivers/scsi/lasi700.c`
- Purpose: PARISC front-end for NCR/Symbios 53c700/710 chips on LASI hardware.
- Important symbols: hardware ID table macros, `lasi700_probe()`, `lasi700_driver_remove()`, and `lasi700_template`.
- Dependencies: PARISC device/IRQ APIs, DMA mask setup, `ioremap`, and the generic NCR 53c700 core via `NCR_700_detect()`, `NCR_700_intr()`, and `NCR_700_release()`.
- Integration role: identifies LASI 700 vs 710 variants, fills `NCR_700_Host_Parameters` with per-chip endianness/clock/burst settings, creates a SCSI host, requests IRQ, and triggers `scsi_scan_host()`.
- Risks: probe assumes `ioremap()` succeeds without checking before use beyond later failure paths; cleanup depends on hostdata being retrievable from `host->hostdata[0]`; DMA mask result is ignored.
- Study notes: 700 variant forces little-endian-on-big-endian mode, while 710 enables `chip710`, `DMODE_FC2`, and burst length 8; core registers live at `dev->hpa.start + 0x100`.
