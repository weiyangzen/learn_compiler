# Research: sources/bpf-next/drivers/net/can/rockchip/rockchip_canfd-ethtool.c

Source group: `group-002358-b5c202b6a183`
Grouped report: `Docs/researches/groups/group-002358-b5c202b6a183_research.md`

## `sources/bpf-next/drivers/net/can/rockchip/rockchip_canfd-ethtool.c`
Purpose: Exposes custom ethtool statistics for Rockchip errata-related anomalies and hardware timestamp support metadata.

Important symbols/configuration:
- Stats keys:
  - `rx_fifo_empty_errors`
  - `tx_extended_as_standard_errors`
- Uses `u64_stats_sync` for lockless stats reads.
- `get_ts_info = can_ethtool_op_get_ts_info_hwts` advertises hardware timestamp capability.

Dependencies:
- `struct rkcanfd_stats` in the shared header.
- Linux ethtool ops and per-CPU-safe `u64_stats` API.

Integration role:
- Initialized from `rkcanfd_ethtool_init()` during registration.
- Surfaces counters incremented in RX erratum 5 handling and TX/RXSTX erratum 6 handling.

Risks:
- Only two custom stats are exported; many other anomalous behaviors remain visible only via logs or generic netdev/CAN stats.

Study notes:
- This file documents which quirks the authors considered worth long-term observability.
