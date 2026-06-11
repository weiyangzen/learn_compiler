# Research: sources/bpf-next/drivers/pci/controller/pci-xgene.c

Source group: `group-002950-68bdbbe347b6`
Grouped report: `Docs/researches/groups/group-002950-68bdbbe347b6_research.md`

## `sources/bpf-next/drivers/pci/controller/pci-xgene.c`
APM X-Gene PCIe root-complex driver for the host bridge itself. It configures outbound windows, inbound DMA apertures, custom config access, clocking, and link reporting; ACPI uses ECAM wrappers while OF uses this platform driver directly.

Important symbols/configuration: `struct xgene_pcie` stores CSR/config bases, clock, link state, and IP version. Config-space routing is through `xgene_pcie_map_bus()`, which writes `RTDID` and chooses type-0 vs type-1 via `xgene_pcie_get_cfg_base()`. `xgene_pcie_setup_ob_reg()` and `xgene_pcie_map_ranges()` build outbound IO/MEM windows; `xgene_pcie_setup_ib_reg()` and `xgene_pcie_parse_map_dma_ranges()` program inbound ranges using three PIM/IBAR regions. `xgene_pcie_config_read32()` includes a v1 RRS visibility quirk fix.

Dependencies/integration: uses clocks, DT `dma-ranges`, PCI host bridge windows, optional ACPI `pci_ecam_ops`, and the separate `pci-xgene-msi` domain readiness check. The OF probe refuses to bind until MSI parent setup is present when configured.

Risks: inbound mapping supports only constrained size classes via `xgene_pcie_select_ib_reg()`; mis-sized `dma-ranges` are warned or rejected. BAR0/1 of the RC are hidden because they back host translations, so generic assumptions about RC config space do not hold. ACPI and OF paths share concepts but use different plumbing.

Study notes: understand this as two planes: outbound translation (`OMR*`, config BAR) and inbound DMA translation (`PIM*`, `IBAR*`). The RRS quirk in `xgene_pcie_config_read32()` is a good example of why host config reads are wrapped.
