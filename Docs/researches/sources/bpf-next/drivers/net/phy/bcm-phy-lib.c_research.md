# Research: sources/bpf-next/drivers/net/phy/bcm-phy-lib.c

Source group: `group-002692-70331273f5bb`
Grouped report: `Docs/researches/groups/group-002692-70331273f5bb_research.md`

## `sources/bpf-next/drivers/net/phy/bcm-phy-lib.c`
- Purpose: shared Broadcom PHY helper library covering EXP/RDB/shadow/misc register access, interrupt handling, APD/EEE/downshift policy, stats, cable test, WOL, LED brightness, and Long-Reach Ethernet configuration.
- Important symbols: the `__bcm_*` helpers are raw MDIO operations, while `bcm_*` wrappers add MDIO bus locking; `bcm_phy_set_eee()`, `bcm_phy_downshift_*()`, `bcm_phy_get_stats()`, cable-test helpers, and `bcm_phy_set/get_wol()` are the major reusable behaviors consumed by vendor drivers.
- Dependencies/integration: exported with `EXPORT_SYMBOL_GPL` for other Broadcom PHY modules. It assumes broad familiarity with Broadcom-specific shadow/EXP/RDB addressing and standard phylib/ethtool cable-test and WOL interfaces.
- Risks/study notes: several helpers intentionally bridge multiple hardware access modes, especially cable test with legacy-vs-RDB switching. Stat collection is shadow-based and additive, so callers must preserve storage across reads if they want monotonic counters.
