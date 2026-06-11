# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-kirin.c

Source group: `group-002947-0831458157d8`
Grouped report: `Docs/researches/groups/group-002947-0831458157d8_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-kirin.c`
Kirin host glue with two PHY models: an embedded Hi3660 PHY implemented inline in this file and an external generic PHY path, plus APB/regmap sideband DBI control, per-slot PERST/CLKREQ GPIO handling, and custom root-bus add logic that releases downstream slot resets. Important symbols are the embedded PHY helpers (`hi3660_pcie_phy_*`), resource/GPIO parsing (`kirin_pcie_get_resource()`, `kirin_pcie_parse_port()`), sideband DBI accessors, and `kirin_pcie_add_bus()`. Integration role is RC-only and board-topology-aware; main risks are complex DT child parsing assumptions, unusual PERST timing split across controller and external slots, and the mixed internal/external PHY support living in one file instead of a cleanly separated PHY driver.
