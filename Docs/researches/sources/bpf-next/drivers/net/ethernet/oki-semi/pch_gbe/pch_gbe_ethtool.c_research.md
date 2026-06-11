# Research: sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe_ethtool.c

Source group: `group-002609-3f0059446be0`
Grouped report: `Docs/researches/groups/group-002609-3f0059446be0_research.md`

## `sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe_ethtool.c`
- Purpose: ethtool operations for the PCH GbE driver: link settings, register dump, WoL, ring sizing, pause config, and driver-specific statistics export.
- Important symbols/configuration: `pch_gbe_gstrings_stats[]` maps `struct pch_gbe_hw_stats` fields to ethtool strings; `pch_gbe_ethtool_ops` registers callbacks; `pch_driver_version` is `"1.01"`.
- Integration role: uses `adapter->mii` for link negotiation control, `pch_gbe_update_stats()` for stat snapshots, and resource management helpers from `pch_gbe_main.c` when ring sizes change.
- Risks: `pch_gbe_set_ringparam()` clamps `tx_pending` using `PCH_GBE_MIN_RXD` instead of `PCH_GBE_MIN_TXD`; currently those constants match, but the expression is semantically wrong. When the interface is running, it swaps out ring structs dynamically, so error handling must preserve old rings carefully.
- Study notes: good file for understanding operator-facing knobs. `get_regs()` dumps both MAC MMIO and all 32 PHY MII registers, which is useful for debugging hardware state.
