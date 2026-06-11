# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/txc43128_phy.c

Source group: `group-002641-bc146a1b4646`
Grouped report: `Docs/researches/groups/group-002641-bc146a1b4646_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/txc43128_phy.c`
Driver for the TXC-43128 CX4 retimer/PHY, with full reset, logic reset, BIST, low-power lane control, and polling-based link maintenance. Important symbols are `TXC_REQUIRED_DEVS`, `TXC_LOOPBACKS`, `struct txc43128_data`, `txc_reset_phy`, `txc_bist_one`, `txc_apply_defaults`, `txc_set_power`, and `falcon_txc_phy_ops`. It depends on MDIO helpers, board PHY init, and Falcon XAUI reset; unlike the Tenxpress path it explicitly does not rely on LASI interrupts and instead polls link state. Risks are periodic logic resets under persistent link-down (`BUG10934_RESET_INTERVAL`), many hardware-specific magic register values, and the distinction between destructive full reset and configuration-preserving logic reset.
