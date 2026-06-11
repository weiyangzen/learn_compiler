# Research: sources/bpf-next/drivers/ata/libata-pata-timings.c

Source group: `group-001044-e07ece2b198f`
Grouped report: `Docs/researches/groups/group-001044-e07ece2b198f_research.md`

## `sources/bpf-next/drivers/ata/libata-pata-timings.c`
Purpose: timing lookup and computation helper for PATA/legacy ATA transfer modes, converting standards-based nanosecond timing tables plus IDENTIFY overrides into controller clock counts.

- Important symbols/configuration: static `ata_timing[]` table for PIO/SWDMA/MWDMA/UDMA modes, quantization macros (`ENOUGH`, `EZ`), merge helper (`ata_timing_merge`), lookup (`ata_timing_find_mode`), main calculator (`ata_timing_compute`).
- Dependencies: `struct ata_timing`, ATA IDENTIFY words (`ATA_ID_FIELD_VALID`, `ATA_ID_EIDE_PIO`, `ATA_ID_EIDE_DMA_MIN`, CFA check via `ata_id_is_cfa`), device `pio_mode` from libata core headers.
- Integration role: reusable utility for controller drivers or common mode-setting code that need exact bus timing fields for chipset programming.
- Risks: mode lookup is table-driven and warns on unknown `xfer_mode`; recursive `ata_timing_compute()` for DMA/UDMA merges in current PIO timing, so bad `adev->pio_mode` state propagates; quantization can distort totals, hence later corrective balancing of `active/recover` and `act8b/rec8b`.
- Study notes: the function first loads standard timings, then applies IDENTIFY-advertised extended cycle times, then quantizes to bus clocks, then merges PIO requirements even for DMA/UDMA because non-data commands still use PIO paths.
