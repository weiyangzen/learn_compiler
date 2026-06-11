# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_pci.c

Source group: `group-003173-402fd471a114`
Grouped report: `Docs/researches/groups/group-003173-402fd471a114_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_pci.c`
- Purpose: portable PCI/chip-specific configuration for AIC7901/AIC7901A/AIC7902 devices: identity matching, silicon revision gating, bug/feature flag setup, SEEPROM/VPD loading, termination control, PCI error handling, and reset-time initialization.
- Important symbols: `ahd_pci_ident_table`; `ahd_find_pci_device()` composes a 64-bit ID and masks HostRAID/IROC bits; `ahd_pci_config()` drives the full attach sequence; `ahd_pci_test_register_access()` validates register mapping; `ahd_check_extport()` loads VPD/SEEPROM or SCB fallback config; `ahd_configure_termination()` programs flexport termination.
- Chip revision logic: `ahd_aic790X_setup()` rejects very old revisions, derives channel from PCI function, then sets extensive `bugs`/`features` depending on pre-B0 vs B+ silicon, including RTI/new IO-cell options/SLOWCRC support.
- Dependencies: `aic79xx_osm.h` and `aic79xx_pci.h`, plus many core routines for EEPROM, VPD parsing, reset/init, flexport access, and negotiation/state setup.
- Integration role: this is the middle layer between Linux PCI discovery and the generic AIC79xx core. It decides whether the part is PCI or PCI-X, enables DAC/high-address DMA, loads persistent board config, and installs `ahd_pci_intr` as the bus-specific interrupt handler.
- Risks: heavy reliance on board EEPROM or scratch-SCB fallback means bad NVRAM can materially alter behavior; silicon workaround flags are revision-sensitive and easy to regress; register-test and PCI error-clear logic pause/unpause the chip and touch multiple modes, so ordering matters.
- Study notes: the high-value path is `ahd_pci_config()`. Then inspect `ahd_aic790X_setup()` for revision-specific behavior and `ahd_check_extport()` for persistence/termination policy.
