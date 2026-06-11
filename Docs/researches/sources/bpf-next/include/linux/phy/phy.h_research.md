# Research: sources/bpf-next/include/linux/phy/phy.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/phy/phy.h`
- Purpose: generic PHY framework header for non-Ethernet PHY providers/consumers.
- Important symbols/config: `enum phy_mode`, `enum phy_media`, `union phy_configure_opts`, `struct phy_ops`, `struct phy`, `struct phy_provider`, plus consumer/provider APIs like `phy_get()`, `phy_create()`, `phy_init()`, `phy_power_on()`, `phy_set_mode_ext()`, `phy_configure()`, `phy_validate()`.
- Dependencies/integration: ties device-tree lookup, runtime PM, regulators, and protocol-specific config payloads (`dp`, `hdmi`, `lvds`, `mipi_dphy`) into one provider/consumer framework. Conditional stubs under `CONFIG_GENERIC_PHY` preserve buildability for consumers.
- Risks: many stub paths return `-ENOSYS`, `-ENODEV`, or `NULL` depending on API, so callers must know the exact convention. Reference counting is split across `init_count` and `power_count`, which means ordering bugs are easy in providers.
- Study notes: this is a different subsystem from PHYLIB despite the similar name. The key distinction is “generic SerDes/PHY blocks” versus Ethernet MDIO-managed PHYs.
