# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_vnd.c

Source group: `group-002630-b89e7fa66ad1`
Grouped report: `Docs/researches/groups/group-002630-b89e7fa66ad1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_vnd.c`
- Purpose: virtual netdevice implementation for RMNET logical interfaces, including stats, MTU/headroom policy, ethtool stats/coalesce, and bridge-slave hooks.
- Important symbols: `rmnet_vnd_start_xmit()` hands packets to `rmnet_egress_handler()`; `rmnet_vnd_setup()` configures the raw-IP netdevice (`ARPHRD_RAWIP`, no L2 header); `rmnet_vnd_newlink()` registers a mux-backed logical device; `rmnet_vnd_do_flow_control()` stops/wakes the TX queue.
- Dependencies/integration: uses handler entry points from `rmnet_handlers.h`, MAP aggregation/config helpers from `rmnet_map.h`, and endpoint/port lookup plus rtnl link ops from `rmnet_config.h`. RX/TX accounting is split between per-CPU packet stats and checksum-specific `ethtool` stats in `priv->stats`.
- Risks: `rmnet_vnd_change_mtu()` assumes `rmnet_get_port_rtnl(priv->real_dev)` succeeds and derives usable MTU from current MAP headroom; mismatched real-device MTU changes require `rmnet_vnd_validate_real_dev_mtu()` / `rmnet_vnd_update_dev_mtu()` to run correctly elsewhere. `needed_headroom` set in setup is static, but real headroom enforcement is dynamic.
- Study notes: ethtool coalesce is repurposed to configure RMNET uplink aggregation (`tx_aggr_max_bytes`, `tx_aggr_max_frames`, `tx_aggr_time_usecs`). `hw_features` advertise RX checksum, IPv4/IPv6 TX checksum, and scatter-gather.
