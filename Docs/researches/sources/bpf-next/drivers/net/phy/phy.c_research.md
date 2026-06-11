# Research: sources/bpf-next/drivers/net/phy/phy.c

Source group: `group-002700-9e49d97f929e`
Grouped report: `Docs/researches/groups/group-002700-9e49d97f929e_research.md`

## `sources/bpf-next/drivers/net/phy/phy.c`
- Purpose: runtime PHY control plane for status reporting, ioctl/ethtool entry points, state-machine scheduling, autoneg start/restart, PLCA, cable tests, loopback, EEE, WoL, and interrupt handling.
- Important symbols/config: `phy_print_status`; `phy_mii_ioctl`/`phy_do_ioctl*`; `phy_trigger_machine`, `_phy_state_machine`, `phy_state_machine`; `phy_start_aneg`, `phy_config_aneg`, `phy_speed_down/up`; PLCA getters/setters; `phy_start_cable_test*`; `phy_loopback`; EEE helpers like `phy_init_eee`, `phy_ethtool_get/set_eee`; WoL and link-ksettings wrappers.
- Dependencies: driver ops on `phydev->drv`; generic helpers from `genphy*`; ethtool/netlink cable-test and extack infrastructure; workqueues; MDIO accessors; PM wakeup handling in IRQ path.
- Integration role: this is the user-facing and stateful half of phylib, bridging netdevice/ethtool/ioctl requests to PHY driver operations and the periodic/event-driven state machine.
- Risks: several paths depend on holding `phydev->lock`; `phy_mii_ioctl` explicitly bypasses normal PHYCONTROL/state assumptions and mutates hardware/state directly; async `phy_speed_down(..., false)` has a suspend/wakeup caveat documented in-code; cable tests temporarily force link-down semantics.
- Study notes: follow `_phy_state_machine()` to understand normal link lifecycle, then `phy_ethtool_ksettings_set()` and `phy_mii_ioctl()` for user-triggered reconfiguration behavior.
