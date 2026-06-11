# Research: sources/bpf-next/drivers/net/can/vcan.c

Source group: `group-002363-a6ac78982fb6`
Grouped report: `Docs/researches/groups/group-002363-a6ac78982fb6_research.md`

## `sources/bpf-next/drivers/net/can/vcan.c`
- **Purpose:** Pure virtual CAN network interface with no hardware transport. It exists for local testing and supports CAN, CAN FD, and CAN XL MTUs.
- **Important symbols/config:** Module param `echo`, TX path `vcan_tx()`, RX helper `vcan_rx()`, capability updater `vcan_set_cap_info()`, MTU change handler, and rtnetlink link registration via `vcan_link_ops`.
- **Dependencies/integration:** Integrates with the CAN networking stack as an rtnl link type (`kind = "vcan"`), using `can_ml_priv` and common SKB helpers (`can_skb_get_data_len`, `can_create_echo_skb`).
- **Risks:** There is intentionally no hardware timing/state model, so it cannot validate controller-like behavior. Driver-level echo changes semantics and stats, but only for testing.
- **Study notes:** Default MTU is `CANXL_MTU`, then `vcan_set_cap_info()` derives advertised capabilities (`CAN_CAP_CC/FD/XL`) from the current MTU.
