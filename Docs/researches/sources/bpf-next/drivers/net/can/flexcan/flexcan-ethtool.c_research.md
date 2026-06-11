# Research: sources/bpf-next/drivers/net/can/flexcan/flexcan-ethtool.c

Source group: `group-002356-ec1278cee5dc`
Grouped report: `Docs/researches/groups/group-002356-ec1278cee5dc_research.md`

## `sources/bpf-next/drivers/net/can/flexcan/flexcan-ethtool.c`
- Purpose: exposes a small ethtool control surface for FlexCAN, mainly ring sizing visibility and one private flag controlling RTR-capable RX mode selection.
- Important symbols/configuration: `FLEXCAN_PRIV_FLAGS_RX_RTR` maps to string `"rx-rtr"`; `flexcan_get_ringparam()` reports mailbox/FIFO depth; `flexcan_set_priv_flags()` flips `FLEXCAN_QUIRK_USE_RX_MAILBOX` depending on hardware capabilities and desired RTR reception behavior.
- Dependencies: uses `struct flexcan_priv` from `flexcan.h` and netdev ethtool hooks; relies on inline helpers `flexcan_active_rx_rtr()`, `flexcan_supports_rx_mailbox[_rtr]()`, and `flexcan_supports_rx_fifo()`.
- Integration role: `flexcan_ethtool_ops` is assigned in `flexcan_probe()`, letting userspace inspect effective RX/TX pending counts and switch between FIFO and mailbox RX policy when the interface is down.
- Risks: the private-flag logic mutates the copied `devtype_data.quirks` at runtime, so behavior depends on current quirk state, not immutable hardware description; the user-facing log text in `flexcan_set_priv_flags()` describes mailbox activation when RTR is disabled, which is easy to misread because mailbox mode may reduce capability versus FIFO mode.
- Study notes: this file is small but important because it is the only visible runtime policy switch for FlexCAN RX mode selection.
