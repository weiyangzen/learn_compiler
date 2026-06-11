# Research: sources/bpf-next/drivers/phy/motorola/Makefile

Source group: `group-002979-dc1cfa4d3d8e`
Grouped report: `Docs/researches/groups/group-002979-dc1cfa4d3d8e_research.md`

## `sources/bpf-next/drivers/phy/motorola/Makefile`
Build wiring for the Motorola PHY subtree:
- `phy-cpcap-usb.o` behind `CONFIG_PHY_CPCAP_USB`
- `phy-mapphone-mdm6600.o` behind `CONFIG_PHY_MAPPHONE_MDM6600`

No logic here beyond object selection; it mirrors the Kconfig split between PMIC USB PHY and modem PHY.
