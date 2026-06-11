# Research: sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-nuss.h

Source group: `group-002665-50a5d90eb45c`
Grouped report: `Docs/researches/groups/group-002665-50a5d90eb45c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-nuss.h`
- Purpose: shared driver interface and state layout for the NUSS core, QoS, switchdev, and CPTS helpers.
- Important symbols/config:
  `struct am65_cpsw_common` aggregates global device state: mapped registers, ALE, ports, DMA channels, PM/runtime state, switch mode, bridge members, devlink, notifiers, and suspend context.
  `struct am65_cpsw_port` holds per-port netdev/phylink/QoS/XDP/timestamp state. `struct am65_cpsw_tx_chn` and `struct am65_cpsw_rx_flow` define DMA/NAPI channel state.
  Quirk bits are `AM65_CPSW_QUIRK_I2027_NO_TX_CSUM` and `AM64_CPSW_QUIRK_DMA_RX_TDOWN_IRQ`.
- Dependencies/integration:
  Includes netdev, phylink, devlink, XDP, ringacc, and `am65-cpsw-qos.h`; it is the central contract across this driver subset.
- Risks:
  Many helper macros encode indexing assumptions (`HOST_PORT_NUM`, `am65_common_get_port(common, id)` subtracts 1). Misuse would cause off-by-one bugs.
  Feature fields such as `is_emac_mode`, `br_members`, `tx_ch_rate_msk`, and suspend context are shared across subsystems, so concurrent or partial updates can have cross-module effects.
- Study notes:
  Use this file first to understand ownership and lifetime of `common`, `port`, RX flows, TX channels, and per-netdev private data before reading the C files.
