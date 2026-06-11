# Research: sources/bpf-next/drivers/ata/pata_sis.c

Source group: `group-001049-c6fad1bb4b6d`
Grouped report: `Docs/researches/groups/group-001049-c6fad1bb4b6d_research.md`

## `sources/bpf-next/drivers/ata/pata_sis.c`
- Purpose: broad SiS PATA family driver spanning pre-UDMA through UDMA133 variants with multiple register layouts.
- Key symbols/config: chipset classification is dynamic in `sis_init_one()` by scanning host bridges, unmasking concealed IDs, and checking revisions; multiple timing writers exist (`sis_old_set_piomode`, `sis_100_set_piomode`, `sis_133_set_piomode`, plus matching DMA functions); cable detection differs for 66/100-era vs 133-era hardware; `sis_fixup()` applies register-layout, latency, and compatibility adjustments.
- Dependencies/integration: several `ata_port_operations` and `ata_port_info` instances encode chipset families; shared symbol `sis_info133_for_sata` is exported for the SiS180 SATA driver, so this file defines cross-driver configuration ABI.
- Risks/study notes: code relies on opaque chipset IDs, hidden bridge probing, and remapped config-register base selection (`0x40` vs `0x70`); some MWDMA support is explicitly “NOT SUPPORTED YET” on certain generations; there is a suspicious `pci_write_config_byte(pdev, port, t1)` in `sis_133_set_piomode()` after reading a dword, worth verifying against upstream intent.
