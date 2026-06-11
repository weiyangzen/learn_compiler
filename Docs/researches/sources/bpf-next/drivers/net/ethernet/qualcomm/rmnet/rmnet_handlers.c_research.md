# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_handlers.c

Source group: `group-002630-b89e7fa66ad1`
Grouped report: `Docs/researches/groups/group-002630-b89e7fa66ad1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_handlers.c`
- Purpose: ingress/egress datapath glue for RMNET virtual devices and bridge mode. It classifies incoming raw/MAP frames, resolves mux endpoints, fixes skb metadata, and sends packets either into GRO (`gro_cells_receive`) or back out with `dev_queue_xmit`.
- Important symbols: `rmnet_rx_handler()` is the RX hook entry; `rmnet_egress_handler()` is the VND TX exit path; `rmnet_map_ingress_handler()`/`rmnet_map_egress_handler()` implement MAP framing; `rmnet_set_skb_proto()` infers `ETH_P_IP`/`ETH_P_IPV6`/`ETH_P_MAP` from payload byte 0.
- Dependencies/integration: depends on endpoint/port lookup from `rmnet_config.h`, checksum/header helpers from `rmnet_map.*`, per-device stats/GRO from `rmnet_vnd.*`, and `struct rmnet_priv`/`struct rmnet_port` internals. `rmnet_vnd_start_xmit()` in `rmnet_vnd.c` feeds into `rmnet_egress_handler()`.
- Risks: ingress linearizes every skb up front; malformed MAP headers, bad mux IDs, missing endpoints, or checksum/header processing failures drop the packet immediately. Egress aggregation returns `-EINPROGRESS` to keep ownership in the aggregator; callers must not free in that case.
- Study notes: `RMNET_EPMODE_VND` terminates packets into a logical rmnet device; `RMNET_EPMODE_BRIDGE` just forwards to `bridge_ep`. MAP v5 checksum-offload packets require `MAP_NEXT_HEADER_FLAG` and an extra header before protocol detection.
