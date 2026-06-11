# Research: sources/bpf-next/drivers/phy/ti/phy-omap-control.c

Source group: `group-002991-4bd893d41e1e`
Grouped report: `Docs/researches/groups/group-002991-4bd893d41e1e_research.md`

## `sources/bpf-next/drivers/phy/ti/phy-omap-control.c`
- Purpose: control-module helper driver exposing exported APIs to other TI PHY drivers for power sequencing, OTG mailbox signaling, and PCIe PCS delay programming.
- Key symbols: exported functions `omap_control_pcie_pcs()`, `omap_control_phy_power()`, `omap_control_usb_set_mode()`, plus match-time `omap_control_phy_type` selection in probe.
- Dependencies/integration/risk: integrates through named MMIO resources (`power`, `otghs_control`, `pcie_pcs`) and optional `sys_clkin` for PIPE3/PCIe clock-frequency encoding. Risk is that this is a shared service layer with side-effect APIs rather than a standalone PHY provider, so callers must match the correct `type`; unsupported types mostly log and return, making misuse easy to miss.
