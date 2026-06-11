# Research: sources/bpf-next/drivers/net/ethernet/tehuti/tn40_phy.c

Source group: `group-002664-3750faa6247f`
Grouped report: `Docs/researches/groups/group-002664-3750faa6247f_research.md`

## `sources/bpf-next/drivers/net/ethernet/tehuti/tn40_phy.c`
- Purpose: phylink glue for TN40xx, connecting the MAC driver to the discovered PHY and translating link events into MAC speed programming and queue state changes.
- Important symbols: `tn40_link_up`, `tn40_link_down`, empty `tn40_mac_config`, `tn40_mac_ops`, `tn40_phy_register`, `tn40_phy_unregister`.
- Dependencies/integration: depends on a registered MDIO bus from `tn40_mdio.c`; creates a phylink instance with `PHY_INTERFACE_MODE_XAUI`, stores `phydev`/`phylink` in `tn40_priv`, and delegates actual speed programming to `tn40_set_link_speed()`.
- Risks: `mac_config()` is a stub, so any mode-dependent MAC setup beyond link-up/down is absent in the visible code; advertised MAC capabilities are minimal relative to the speed cases supported by `tn40_set_link_speed()`.
- Study notes: the file is intentionally small; most real behavior lives in phylink core and the speed-programming routine in `tn40.c`.
