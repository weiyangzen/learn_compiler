# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/bfi_enet.h

Source group: `group-002420-2873071dbebe`
Grouped report: `Docs/researches/groups/group-002420-2873071dbebe_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfi_enet.h`
- Purpose: main Ethernet firmware ABI, covering datapath descriptors, ENET control messages, and statistics layouts.
- Important symbols/configuration: descriptor formats for Tx/Rx/CQ (`bfi_enet_txq_entry`, `bfi_enet_rxq_entry`, `bfi_enet_cq_entry`), queue/config structs (`bfi_enet_tx_cfg_req`, `bfi_enet_rx_cfg_req`), RSS/MAC/VLAN/pause/loopback/stats requests, and `enum bfi_enet_h2i_msgs` / `enum bfi_enet_i2h_msgs`. The file explicitly requires big-endian field writes.
- Dependencies/integration: uses `bfi_msgq_mhdr`, so these commands travel through `bfa_msgq`. `bna_enet.c` constructs and parses several of these messages directly: attr, pause, admin-up, loopback, and stats.
- Risks/study notes: fixed-size arrays and packed structs make this ABI brittle. `msg_id`, `enet_id`, `num_entries`, and manual `htons`/`htonl` handling are central to correct routing and sizing.
