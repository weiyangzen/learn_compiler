# Research: sources/bpf-next/drivers/net/ethernet/sfc/Kconfig

Source group: `group-002635-538f91e4b750`
Grouped report: `Docs/researches/groups/group-002635-538f91e4b750_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/Kconfig`
Purpose: Kconfig for Solarflare/Xilinx SFC Ethernet drivers and optional feature blocks.

- Important symbols/config: `SFC`, `SFC_MTD`, `SFC_MCDI_MON`, `SFC_SRIOV`, `SFC_MCDI_LOGGING`, plus sourced submenus `falcon/Kconfig` and `siena/Kconfig`.
- Dependencies: `SFC` requires `PCI` and `PTP_1588_CLOCK_OPTIONAL`, and selects `MDIO`, `CRC32`, `NET_DEVLINK`; optional symbols add `MTD`, `HWMON`, `PCI_IOV`, and `INET` constraints.
- Integration role: top-level feature matrix for the SFC stack, spanning both older SFC9100-family and EF100-family support.
- Risks/study notes: the `!(SFC=y && MTD=m)` / `!(SFC=y && HWMON=m)` guards prevent invalid built-in/module mixtures. This file is purely build/config policy.
