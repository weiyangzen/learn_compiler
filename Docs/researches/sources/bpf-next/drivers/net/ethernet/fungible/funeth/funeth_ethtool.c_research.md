# Research: sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_ethtool.c

Source group: `group-002459-505e13fe63e6`
Grouped report: `Docs/researches/groups/group-002459-505e13fe63e6_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_ethtool.c`
Purpose: implements the `ethtool_ops` surface for `funeth`: link settings, pause/FEC, queue counts, ring sizes, RSS, stats, register dumps, module EEPROM, coalescing, and timestamp capabilities.

Important symbols/configuration:
- `FUNETH_MIN_QDEPTH` enforces power-of-2 queue depths with a minimum of 8.
- String tables: `mac_tx_stat_names`, `mac_rx_stat_names`, `txq_stat_names`, `xdpq_stat_names`, `rxq_stat_names`, `tls_stat_names`.
- Link conversion helpers:
  - `fun_link_modes_to_ethtool()`
  - `fun_advert_modes()`
  - `fun_speed_to_link_mode()`
  - `fun_port_type()`
- Settings handlers:
  - `fun_get_link_ksettings()`, `fun_set_link_ksettings()`
  - `fun_get_pauseparam()`, `fun_set_pauseparam()`
  - `fun_get_fecparam()`, `fun_set_fecparam()`
- Queue/ring tuning:
  - `fun_get_coalesce()`, `fun_set_coalesce()`
  - `fun_get_channels()`, `fun_set_channels()`
  - `fun_get_ringparam()`, `fun_set_ringparam()`
- RSS:
  - `fun_get_rxfh_*`, `fun_get_rxfh()`, `fun_set_rxfh()`
- Stats:
  - `fun_get_sset_count()`, `fun_get_strings()`, `fun_get_ethtool_stats()`
  - MAC/pause/FEC/RMON helpers reading `fp->stats`
- Module EEPROM:
  - `fun_get_port_module_page()`
- Registration:
  - static `fun_ethtool_ops`
  - `fun_set_ethtool_ops()`

Dependencies:
- Linux ethtool/netdevice core, NVMe MMIO register offsets, netlink extack.
- Internal driver APIs and state: `funeth.h`, `fun_port.h`, `funeth_txrx.h`, `fun_port_write_cmd()`, `fun_port_read_cmd()`, `fun_replace_queues()`, `fun_change_num_queues()`, `fun_config_rss()`, `fun_submit_admin_sync_cmd()`.
- Driver-private fields such as `fp->advertising`, `fp->port_caps`, queue arrays, RSS config buffers, DMA stats area.

Integration role:
- This is the operator-facing control plane for runtime tuning.
- It translates Linux ethtool abstractions into firmware/admin-port commands and in-memory queue reconfiguration.
- Statistics bridge together HW DMA counters, per-queue software counters, XDP, and kTLS counters.

Risks:
- `fun_get_regs()` exposes raw MMIO register layout assumptions tied to NVMe-style BAR layout.
- Queue/ring changes while device is up depend on disruptive queue replacement or incremental reconfiguration; failures can affect datapath availability.
- FEC/pause/link-mode mapping is capability-bit driven; missing support bits can silently constrain what ethtool can express.
- `fun_set_rxnfc()` is effectively stubbed to success, so callers may assume functionality that is not implemented.
- RSS updates persist local copies even when applied live; correctness depends on `fun_config_rss()` succeeding before cache update on running devices.

Study notes:
- Track the queue-management calls in `funeth_main.c` for the actual up/down semantics behind `set_channels` and `set_ringparam`.
- Stats layout assumes exact ordering of DMA-populated port stats enums defined elsewhere.
