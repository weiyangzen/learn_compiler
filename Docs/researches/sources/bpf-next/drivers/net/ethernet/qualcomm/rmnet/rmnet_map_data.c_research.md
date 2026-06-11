# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_map_data.c

Source group: `group-002630-b89e7fa66ad1`
Grouped report: `Docs/researches/groups/group-002630-b89e7fa66ad1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_map_data.c`
- Purpose: core RMNET MAP data-plane implementation: checksum validation/offload metadata, MAP header build/parse, frame deaggregation, and uplink aggregation.
- Important symbols: `rmnet_map_checksum_downlink_packet()` validates v4/v6 trailer-based checksum offload; `rmnet_map_checksum_uplink_packet()` emits v4 or v5 UL metadata; `rmnet_map_process_next_hdr_packet()` handles MAPv5 “next header”; `rmnet_map_deaggregate()` splits aggregated frames; `rmnet_map_tx_aggregate()` coalesces outgoing MAP frames using `hrtimer` + workqueue state in `struct rmnet_port`.
- Dependencies/integration: tied to skb checksum state (`CHECKSUM_PARTIAL`, `CHECKSUM_UNNECESSARY`), Linux IP/TCP/UDP helpers, and RMNET per-port aggregation fields/config from `rmnet_config.h`. Used directly by `rmnet_handlers.c` and indirectly exposed via ethtool coalesce in `rmnet_vnd.c`.
- Risks: many parser paths hard-fail on malformed lengths/flags; MAPv5 data packets without `MAP_NEXT_HEADER_FLAG` are treated as invalid during deaggregation. Aggregation mutates ownership and timing under `agg_lock`; race-sensitive code uses `agg_state == -EINPROGRESS` as a state flag. IPv6 checksum handling assumes no extension headers.
- Study notes: v4/v6 UL checksum offload complements transport checksum fields before transmit. Sparse traffic bypasses aggregation via `RMNET_AGG_BYPASS_TIME_NSEC`; configured defaults are `4096` bytes, `1` frame, `800` usec.
