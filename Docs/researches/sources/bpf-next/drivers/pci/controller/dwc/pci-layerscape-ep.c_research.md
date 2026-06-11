# Research: sources/bpf-next/drivers/pci/controller/dwc/pci-layerscape-ep.c

Source group: `group-002946-f2a42675778a`
Grouped report: `Docs/researches/groups/group-002946-f2a42675778a_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pci-layerscape-ep.c`
- Purpose: NXP Layerscape endpoint-mode glue driver for multiple SoCs, adding PF LUT/event handling, multi-function DBI offset support, and linkup/linkdown notifications.
- Important symbols/configuration:
  - `struct ls_pcie_ep_drvdata` supplies per-family DBI function offset and optional ops tables.
  - `struct ls_pcie_ep` stores DWC pointer, EPC feature table, IRQ, saved link capability register, endianness, and drvdata.
  - PF LUT / PME message registers are used to detect link up/down/hot reset and restore lost `PCI_EXP_LNKCAP` fields on link-up.
- Dependencies:
  - DesignWare EP framework, IRQ handler for PME events, DT `regs` resource and named `"pme"` IRQ.
  - Endianness can be switched by DT `big-endian`.
- Integration role:
  - `ls_pcie_ep_event_handler()` handles PF message events, marks config ready, restores LNKCAP, and calls `dw_pcie_ep_linkup()` / `dw_pcie_ep_linkdown()`.
  - `get_dbi_offset` enables per-function DBI windows for SoCs where functions are spaced apart.
  - EPC features are adjusted dynamically from EP function caps in `ls_pcie_ep_init()`.
- Risks:
  - `drvdata->dw_pcie_ops` exists in struct but is unused by provided match data; `pci->ops` is set from it and may end up `NULL`.
  - Probe allocates a fresh `pci_epc_features` but only explicitly sets a few fields; the rest rely on zeroed defaults and DWC common behavior.
- Study notes: link capability restore after link loss is the key non-generic behavior here; the endpoint loses initial RCW-programmed values and the driver patches them back.
