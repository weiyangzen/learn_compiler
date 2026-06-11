# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/cmsg.c

Source group: `group-002603-f7936d0db093`
Grouped report: `Docs/researches/groups/group-002603-f7936d0db093_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/cmsg.c`
- Purpose: allocates, transmits, queues, and dispatches flower control messages exchanged with firmware.
- Important symbols/configuration:
  - Builders: `nfp_flower_cmsg_alloc()`, `..._mac_repr_start/add()`, `..._portmod()`, `..._portreify()`.
  - RX fast paths: direct handling for flow stats, MTU acks, tunnel-neigh acks, and port reify acks.
  - Deferred processing uses two skb queues (`cmsg_skbs_high`, `cmsg_skbs_low`) and `cmsg_work`.
- Dependencies:
  - Uses `nfp_app_ctrl_msg_alloc()` / `nfp_ctrl_tx()` for transport.
  - Dispatch targets include tunnel keepalive/route handlers, QoS stats, LAG unprocessed-message handler, merge hint processing, repr lookup.
- Integration role:
  - Central flower firmware message pump for representor lifecycle, link/MTU updates, stats, tunnel neighbor housekeeping, and merge hints.
- Risks:
  - Queue overflow drops control messages at `NFP_FLOWER_WORKQ_MAX_SKBS`.
  - Some handlers consume `skb`, others store it; ownership must remain exact.
  - Merge-hint handling assumes exactly two subflows and a valid host context lookup.
- Study notes:
  - `nfp_flower_cmsg_rx()` is the key entry: it triages fast-path vs deferred work.
  - `nfp_flower_process_mtu_ack()` is a specialized synchronization hook used by representor MTU change code in `main.c`.
