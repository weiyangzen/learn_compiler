# Research: sources/bpf-next/include/drm/drm_pciids.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_pciids.h`
Purpose: static PCI ID table macro for Radeon-family device matching. Important symbol: `radeon_PCI_IDS`, a macro expanding to many `{ vendor, device, ..., driver_data }` entries plus `{0,0,0}` sentinel, with `driver_data` combining `CHIP_*` and `RADEON_*` flags. Dependencies: PCI core table format and chip/flag enums defined elsewhere. Integration role: consumed by Radeon PCI driver tables to identify hardware generation/features at probe time; risks are purely data quality issues: wrong IDs, wrong flags, or stale coverage. Study notes: read this alongside the driver’s `pci_driver.id_table` and chip-setup code that interprets the bit flags.
