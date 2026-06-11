# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-designware.c

Source group: `group-002947-0831458157d8`
Grouped report: `Docs/researches/groups/group-002947-0831458157d8_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-designware.c`
Core shared implementation for DesignWare controllers: resource mapping, version/capability discovery, DBI/DBI2 accessors, iATU programming, link wait logic, common setup, parent-bus address translation, and optional eDMA detection/probing. Important symbols include `dw_pcie_get_resources()`, `dw_pcie_prog_outbound_atu()`, `dw_pcie_prog_inbound_atu()`, `dw_pcie_iatu_detect()`, `dw_pcie_wait_for_link()`, `dw_pcie_setup()`, capability removal/find helpers, and the eDMA path (`dw_pcie_edma_detect()`). This file is the abstraction boundary every host/EP/glue driver depends on; key risks are strict iATU alignment/region-limit rules, fallback heuristics for legacy vs unrolled ATU/eDMA layouts, and DT-vs-fixup address translation assumptions in `dw_pcie_parent_bus_offset()`.
