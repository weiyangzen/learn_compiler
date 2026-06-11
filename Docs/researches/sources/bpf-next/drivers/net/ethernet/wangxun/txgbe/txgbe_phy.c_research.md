# Research: sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_phy.c

Source group: `group-002675-c6eac9e35df6`
Grouped report: `Docs/researches/groups/group-002675-c6eac9e35df6_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_phy.c`
Purpose: PHY/phylink bring-up and teardown for `txgbe`, including three paths: AML-specific handoff, external copper PHY attach, and SFP/PCS plumbing for non-copper devices.

Important symbols/configuration:
- `txgbe_swnodes_register()` fabricates software nodes for GPIO, DesignWare I2C, SFP, and phylink. GPIO lines 0..5 are hard-mapped to SFP signals.
- `txgbe_pcs_read()/write()` expose the internal XPCS via a Clause 45 `mii_bus` using `TXGBE_XPCS_IDA_ADDR/DATA`.
- `txgbe_phylink_init()` sets `phylink_config`, choosing `PHY_INTERFACE_MODE_XAUI` for copper and `10GBASER` plus SFP-backed firmware node for pluggables.
- `txgbe_mac_link_up()/down()` are the MAC-side link state transitions; they program MAC speed bits, RX/TX enable, pause, PTP cyclecounter reset, and VF link notifications.

Dependencies:
- Linux phylink/phylib/XPCS, software nodes/property API, gpiochip, regmap, clock lookup, platform devices.
- WangXun common library calls such as `wx_fc_enable`, `wx_ping_all_vfs_with_link_status`, `wx_ptp_reset_cyclecounter`, `wx_phy_read_reg_mdi_c45`.

Integration role:
- `txgbe_init_phy()` is the orchestration entrypoint. It chooses the hardware path, then stages software node registration, PCS MDIO, phylink creation, GPIO, clock, I2C, and SFP device registration with ordered unwind.
- `txgbe_link_irq_handler()` bridges device link interrupts into phylink, using PCS change notification when PCS exists, otherwise direct MAC notification.

Risks:
- Cleanup is asymmetric by hardware type; AML and copper-SP paths bypass the SFP/I2C/node teardown path, so future changes must preserve that split.
- `txgbe_mac_config()` is empty, so negotiation-dependent MAC tuning must be handled elsewhere or is currently unsupported here.
- `txgbe_i2c_register()` creates a regmap but does not store it; correctness depends on the DesignWare child locating the parent-mapped register interface indirectly.
- Link IRQ reports only up/down from `TXGBE_CFG_PORT_ST`; richer state changes are not surfaced here.

Study notes:
- Read this with `struct txgbe_nodes` and register macros from `txgbe_type.h`.
- The file is mostly infrastructure glue: software-node topology, bus registration, and phylink lifecycle rather than PHY algorithms.
