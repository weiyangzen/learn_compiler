# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/Kconfig

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/Kconfig`
- Purpose and symbols: exposes `CONFIG_LAN966X_SWITCH` and optional `CONFIG_LAN966X_DCB`; requires MMIO, OF, switchdev, optional PTP clock support, and selects `PHYLINK`, `PAGE_POOL`, `VCAP`, `FDMA`.
- Integration, risks, study notes: this is the feature gate for the switch driver’s large subsystem surface. `LAN966X_DCB` defaults on, so DCB behavior in the codebase should be treated as part of the normal build, not an edge path.
