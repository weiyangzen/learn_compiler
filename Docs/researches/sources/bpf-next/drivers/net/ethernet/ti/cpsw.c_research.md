# Research: sources/bpf-next/drivers/net/ethernet/ti/cpsw.c

Source group: `group-002666-ff34af773877`
Grouped report: `Docs/researches/groups/group-002666-ff34af773877_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw.c`
- Legacy CPSW netdev driver for TI switch IP, covering probe/remove, net_device ops, ALE/VLAN programming, PHY link management, CPDMA RX/TX, CPTS timestamping, XDP receive/transmit, and suspend/resume. It supports both shared-switch mode and `dual_emac` mode, with `usage_count` gating shared hardware lifetime.
- Key configuration and symbols: module params `debug_level`, `ale_ageout`, `rx_packet_max`, `descs_pool_size`; `for_each_slave`; `cpsw_ndo_open/stop/start_xmit`; `cpsw_rx_handler`; `cpsw_adjust_link`; `cpsw_probe_dt` parsing older DT properties (`slaves`, `active_slave`, `cpdma_channels`, `bd_ram_size`, `mac_control`, child `slave` nodes with `phy-handle`/`phy_id`/fixed-link). Main dependencies are `cpsw_ale`, `cpsw_priv`, `cpsw_sl`, `cpts`, and `davinci_cpdma`.
- Integration/risk notes: RX path reuses page-pool pages and can redirect via XDP before building SKBs; multicast/VLAN state is synchronized into ALE; dual-EMAC shares ALE/DMA/IRQs across netdevs, so open/stop/error handling is stateful and easy to regress. The file is a good reference for classic CPSW behavior before the switchdev split in `cpsw_new.c`.
