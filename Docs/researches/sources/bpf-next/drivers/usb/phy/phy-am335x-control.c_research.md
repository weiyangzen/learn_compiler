# Research: sources/bpf-next/drivers/usb/phy/phy-am335x-control.c

Source group: `group-003448-064503fa2656`
Grouped report: `Docs/researches/groups/group-003448-064503fa2656_research.md`

## `sources/bpf-next/drivers/usb/phy/phy-am335x-control.c`
- Purpose: AM335x USB control-module helper exposing PHY power/wakeup operations via a small function table.
- Important symbols: `struct am335x_control_usb`, `struct phy_control`, `am335x_phy_power`, `am335x_phy_wkup`, `am335x_get_phy_control()`.
- Dependencies/configuration: DT-compatible `"ti,am335x-usb-ctrl-module"`, named MMIO resources `"phy_ctrl"` and `"wakeup"`, and consumers that follow the `ti,ctrl_mod` phandle.
- Integration role: separates SoC control-module register programming from the per-PHY driver. `phy-am335x.c` looks up this control object and delegates power/wakeup toggles to it.
- Risks: invalid PHY IDs only trigger `WARN_ON(1)` and return. Power-up behavior relies on a fixed 1 ms delay after writes.
- Study notes: conceptually this is a control provider object, not a PHY by itself.
