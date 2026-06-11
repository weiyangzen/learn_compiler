# Research: sources/bpf-next/include/linux/phy.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/phy.h`
- Purpose: core PHYLIB header for Ethernet PHY discovery, bus management, device state, driver callbacks, MMD access, ethtool/EEE/PLCA/LED/cable-test support, and generic helpers.
- Important symbols/config: `phy_interface_t` enum and bitmap helpers; `struct mii_bus`, `struct phy_device`, `struct phy_driver`; state machine enum `phy_state`; MDIO/PHY access helpers like `phy_read()`, `phy_write()`, `phy_modify_*()`; many feature flags (`PHY_POLL`, `PHY_MAC_INTERRUPT`, `PHY_F_*`).
- Dependencies/integration: ties together MDIO (`linux/mdio.h`), ethtool linkmode state, netdevices, SFP/phylink, LED triggers, PTP timestamping, MACsec, PLCA, and cable diagnostics. It is the main contract between PHY core and individual PHY drivers.
- Risks: large callback surface means partial driver implementations are common; many capabilities are optional and mode-dependent. Locking/context rules are important: unlocked `__phy_*` helpers require MDIO bus lock, and blocking bus ops must not run in interrupt context.
- Study notes: separate mental models help: `mii_bus` for transport, `phy_device` for runtime instance/state, `phy_driver` for hardware behavior. The modern additions here are notable: MSE diagnostics, PLCA, PHY LEDs, topology, and richer stats hooks.
