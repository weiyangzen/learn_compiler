# Research: sources/bpf-next/drivers/net/phy/marvell-88x2222.c

Source group: `group-002694-cbbe4ea8f37b`
Grouped report: `Docs/researches/groups/group-002694-cbbe4ea8f37b_research.md`

## `sources/bpf-next/drivers/net/phy/marvell-88x2222.c`
- Purpose: driver for Marvell `88X2222` dual-port transceiver bridging host-side XAUI to line-side `10GBASE-R`, `1000BASE-X`, or `SGMII`, with support for SFP/phy_port-managed line interface switching.
- Important symbols/config: `struct mv2222_data` holds current `line_interface`, supported line modes, and SFP link state. Core control registers are vendor PCS config/reset, 1GBASE-X/SGMII BMCR/BMSR/advertisement, and a PHY-specific status register used for resolved speed/duplex.
- Dependencies: phylib clause-45 helpers, `phy_port`/SFP sideband integration, `linux/phy_port.h`, and Marvell PHY IDs. The attach path uses `phy_port_ops` callbacks `configure_mii`, `link_up`, and `link_down`.
- Integration role: `probe()` seeds a broad supported-linkmode mask; `attach_mii_port()` advertises supported line interfaces to an attached port; `mv2222_configure_serdes()` selects line mode and triggers reconfiguration; runtime status logic can swap between 10G and 1G/SGMII modes when autoneg times out.
- Risks: both `mv2222_read_status_10g()` and `_1g()` use function-static `timeout` counters shared across all instances and ports, which is unsafe for multi-device systems. Mode switching is stateful and can flip line type after only a few failed polls. `line_interface == PHY_INTERFACE_MODE_NA` means “SFP absent / not configured”, so many paths intentionally no-op.
- Study notes: this driver is less a simple PHY and more a managed media converter. The interplay among `mv2222_swap_line_type()`, `mv2222_config_aneg()`, and `phy_port` callbacks is the main control-flow to understand.
