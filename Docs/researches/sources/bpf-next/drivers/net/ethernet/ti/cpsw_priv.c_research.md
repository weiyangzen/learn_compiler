# Research: sources/bpf-next/drivers/net/ethernet/ti/cpsw_priv.c

Source group: `group-002666-ff34af773877`
Grouped report: `Docs/researches/groups/group-002666-ff34af773877_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw_priv.c`
- Shared implementation core for both drivers: interrupt control, NAPI pollers, RX VLAN decapsulation, common probe-time hardware init, XDP/page-pool plumbing, TX timeout recovery, channel budget splitting, traffic shaping, MQPRIO/CBS, clsflower policer offload, and CPTS hardware timestamp programming.
- Important symbols: global function pointer `cpsw_slave_index`, `cpsw_init_common`, `cpsw_split_res`, `cpsw_fill_rx_channels`, `cpsw_create_xdp_rxqs`, `cpsw_run_xdp`, `cpsw_ndo_set_tx_maxrate`, `cpsw_ndo_setup_tc`, and `cpsw_hwtstamp_{get,set}`. Dependencies span ALE, sliver MAC wrapper, CPDMA, CPTS, page_pool, XDP, flow offload, and runtime PM.
- Integration/risk notes: `cpsw_slave_index` is process-global state set by each driver probe, so concurrent use of both front-end drivers would rely on them agreeing on semantics. `cpsw_init_common()` hardcodes classic ALE device ID `"cpsw"` and version-specific register layouts, while the QoS code tightly couples CPDMA rate limiting, FIFO shaping, and link-speed-derived budget splitting.
