# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_b0.h

Source group: `group-002392-d5ff1b573a81`
Grouped report: `Docs/researches/groups/group-002392-d5ff1b573a81_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_b0.h`
- Purpose: declarations for B0 capability presets, ops table, and selected helper functions shared across the driver.
- Important symbols/config: `hw_atl_b0_caps_*`, aliases mapping `aqc* s` variants to the same caps, `hw_atl_ops_b0`, public helpers for ring init/receive, RSS control, MAC address set, flow control, loopback, IRQs, and packet filters.
- Dependencies/integration: used by PCI board matching and by code that needs specific B0 helper entrypoints beyond the ops table.
- Risks/study notes: aliasing `hw_atl_ops_b1` to `hw_atl_ops_b0` signals that “B1” devices reuse this implementation in the visible subset.
