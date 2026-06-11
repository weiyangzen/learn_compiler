# Research: sources/bpf-next/drivers/ata/pata_hpt37x.c

Source group: `group-001047-30b1b86f58f1`
Grouped report: `Docs/researches/groups/group-001047-30b1b86f58f1_research.md`

## `sources/bpf-next/drivers/ata/pata_hpt37x.c`
HighPoint HPT370/370A/372/302/371/372A/374 libata PCI driver for PATA/UDMA66-133 controllers. It is table-driven around `struct hpt_clock` timing words and `struct hpt_chip` clock capabilities, then selects a chipset-specific `ata_port_operations` profile and `ata_port_info` during `hpt37x_init_one()`.

- Important symbols: `hpt37x_timings_{33,50,66}` encode PCI config timing words; `hpt37x_find_mode()` resolves mode-to-register data from `host->private_data`; `hpt370_filter`, `hpt370a_filter`, `hpt372_filter` blacklist unsafe DMA/UDMA modes for specific drives or SATA bridges; `hpt37x_pre_reset()` resets channel state machines and disables “fast interrupt prediction”.
- Clocking/config: `hpt37x_pci_clock()` measures PCI clock from BAR4/0x90 or a BIOS fallback path; `hpt37x_clock_slot()` maps frequency bands to timing tables; `hpt37x_calibrate_dpll()` plus `0x5b/0x5c` config writes switch some parts to DPLL-based 50/66 MHz timings when native clock tables are missing or unsuitable.
- DMA/cable handling: older HPT370 uses `hpt370_bmdma_stop()` with aggressive engine reset, later chips use `hpt37x_bmdma_stop()` and BW status checks; HPT374 function 1 uses `hpt374_fn1_cable_detect()` because cable-sense routing differs.
- Integration role: PCI probe chooses subtype by device ID plus revision, programs generic PCI latency/cache settings, optionally disables ghost channels on HPT371, then delegates to `ata_pci_bmdma_init_one()` with selected timings in `private_data`.
- Risks/study notes: timing selection is entirely magic-value driven; subtype detection is revision-sensitive; there are explicit `BUG()` paths if a transfer mode is missing from the timing table; DPLL stabilization failure hard-aborts probe.
