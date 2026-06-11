# Research: sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_type.h

Source group: `group-002675-c6eac9e35df6`
Grouped report: `Docs/researches/groups/group-002675-c6eac9e35df6_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_type.h`
Purpose: central type/register/constants header for the physical-function `txgbe` driver.

Important symbols/configuration:
- Device and subsystem IDs distinguish SP/WX1820/AML variants and interface modes.
- Register map includes PHY/XPCS (`TXGBE_XPCS_IDA_*`), GPIO/I2C blocks, link status, interrupt bits, flow director state, and AML-specific MAC registers.
- ABI-relevant mailbox/firmware message structs include `txgbe_hic_get_module_info`, `txgbe_hic_ephy_setlink`, `txgbe_hic_ephy_getlink`, and `txgbe_hic_i2c_read`.
- `struct txgbe_nodes` models the software-node/property layout used for GPIO/I2C/SFP/phylink registration.
- `struct txgbe` extends the shared `wx` core with PHY/PCS, GPIO/I2C/SFP, clock lookup, IRQ metadata, flow director state, and link advertisement masks.

Dependencies:
- Linux property, IRQ, PHY, ethtool link-mode macros, and shared WangXun `wx_type.h`.

Integration role:
- Supplies the constants and structs consumed by PHY code, mailbox code, flow director, and likely the broader PF driver.
- `NODE_PROP` and `enum txgbe_swnodes` directly shape the software-node construction in `txgbe_phy.c`.

Risks:
- This file mixes hardware register layout, wire/message structs, feature flags, and driver-private state; changes here have wide blast radius.
- Firmware/mailbox structs are layout-sensitive and must stay packed-by-convention-compatible with device firmware expectations.

Study notes:
- The most relevant pieces for this subset are the XPCS/I2C/GPIO register definitions and the `struct txgbe`/`struct txgbe_nodes` layout that `txgbe_phy.c` consumes.
