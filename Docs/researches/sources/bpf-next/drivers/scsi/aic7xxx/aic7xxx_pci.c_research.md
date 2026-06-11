# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_pci.c

Source group: `group-003175-02b13478de3e`
Grouped report: `Docs/researches/groups/group-003175-02b13478de3e_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_pci.c`
- Purpose: chipset/product-specific PCI identification, EEPROM/termination handling, external SCB RAM probing, PCI error handling, and low-level PCI chip initialization.
- Important symbols/config: `ahc_pci_ident_table[]`, many `ahc_*_setup()` chip setup functions, `DEVCONFIG` bit definitions, `ahc_find_pci_device()`, `ahc_pci_config()`, `check_extport()`, `configure_termination()`, `ahc_probe_ext_scbram()`, `ahc_pci_test_register_access()`.
- Dependencies/integration: consumes IDs from `aic7xxx_pci.h`, EEPROM helpers from `aic7xxx_93cx6.h`, register macros/core services from `aic7xxx_inline.h` and `aic7xxx_osm.h`; feeds initialized state into generic `ahc_init()` and interrupt registration.
- Notable behavior: setup functions encode model-specific features/bugs/instruction RAM sizes; `ahc_pci_config()` restores/records config-space state, selects defaults vs SEEPROM policy, enables paging, and sets bus hooks `bus_intr`/`bus_chip_init`.
- Risks/study notes: hardware policy is highly conditional on chip revision, connector topology, and SEEPROM contents; external SRAM probing mutates hardware state and infers parity/timing support heuristically; cable/termination code is old and board-specific, so regressions likely cluster here when refactoring detection or power-management logic.
