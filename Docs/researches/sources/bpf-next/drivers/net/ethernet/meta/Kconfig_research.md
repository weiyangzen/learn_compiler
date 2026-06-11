# Research: sources/bpf-next/drivers/net/ethernet/meta/Kconfig

Source group: `group-002584-14a9fc0c461c`
Grouped report: `Docs/researches/groups/group-002584-14a9fc0c461c_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/Kconfig`
- Purpose: introduces the Meta vendor menu and the `FBNIC` driver configuration option.
- Important symbols/configuration: `NET_VENDOR_META` gates Meta NIC questions; `FBNIC` is tristate with platform constraints (`64BIT || COMPILE_TEST`, `!S390`, `MAX_SKB_FRAGS < 22`, `PCI_MSI`, `PTP_1588_CLOCK_OPTIONAL`) and selects `NET_DEVLINK`, `PAGE_POOL`, `PCS_XPCS`, `PHYLINK`, `PLDMFW`.
- Dependencies: Kconfig-level dependencies show the driver expects MSI-X, PTP support hooks, devlink, phylink, and PLDM firmware support.
- Integration role: build-time entry point for the Meta host NIC subtree.
- Risks: `MAX_SKB_FRAGS < 22` is an unusual hard dependency and can silently make the driver unavailable in some configs.
- Study notes: this file is the quickest way to understand the driver’s platform assumptions before reading code.
