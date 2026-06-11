# Research: sources/bpf-next/drivers/pci/controller/pci-thunder-pem.c

Source group: `group-002950-68bdbbe347b6`
Grouped report: `Docs/researches/groups/group-002950-68bdbbe347b6_research.md`

## `sources/bpf-next/drivers/pci/controller/pci-thunder-pem.c`
Cavium Thunder PEM host quirk/driver for roots whose own bridge config space is not accessible through normal generic ECAM semantics. It special-cases bridge device access through PEM sideband registers while using generic ECAM for downstream devices.

Important symbols/configuration: `struct thunder_pem_pci` stores PEM MMIO base plus synthesized EA fragments. `thunder_pem_bridge_read()` and `thunder_pem_bridge_write()` implement 32-bit sideband config cycles via `PEM_CFG_RD/WR`, including synthesized MSI-X/EA content and write masking for W1C/read-only bits. `thunder_pem_init()` computes the fixed MSI-X BAR EA entry from the PEM resource. Two ECAM op tables exist: platform OF and ACPI.

Dependencies/integration: uses `pci_ecam` core with a non-standard `THUNDER_PCIE_ECAM_BUS_SHIFT`; ties into `pci-host-common` platform probing; under ACPI it may derive PEM resources from `_CRS` or legacy segment/node formulas.

Risks: bridge emulation is register- and offset-specific up to 2 KiB only; partial-width writes require read-modify-write and careful W1C masking; legacy ACPI resource derivation depends on segment/node numbering conventions. The synthetic EA/MSI-X data means config-space views are curated, not literal.

Study notes: separate “bridge device on first bus” from “real endpoints behind it.” The bridge path is the interesting part; generic config access remains in place for non-root buses.
