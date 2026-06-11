# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfd3/dp.c

Source group: `group-002604-320b5bdf2ffb`
Grouped report: `Docs/researches/groups/group-002604-320b5bdf2ffb_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfd3/dp.c`
- Purpose: NFD3 datapath implementation for TX, RX, control queue handling, metadata prepend/parse, checksum/TSO offload, XDP/XSK fast paths, and NAPI polling.
- Important symbols/config:
  - TX ring gating: `nfp_nfd3_tx_ring_should_wake()/stop()`, `nfp_nfd3_tx_ring_stop()`.
  - TX prep: `nfp_nfd3_tx_tso()`, `nfp_nfd3_tx_csum()`, `nfp_nfd3_prep_tx_meta()`, `nfp_nfd3_tx()`.
  - Completion paths: `nfp_nfd3_tx_complete()`, `nfp_nfd3_xdp_complete()`.
  - RX parsing: `nfp_nfd3_parse_meta()`, `nfp_nfd3_rx_csum()`, `nfp_nfd3_rx()`, `nfp_nfd3_poll()`.
  - Control plane data path: `nfp_nfd3_ctrl_tx_one()`, `nfp_ctrl_rx_one()`, `nfp_nfd3_ctrl_poll()`.
- Dependencies: `nfd3.h` descriptor layout, core `nfp_net` TX/RX helpers, TLS/IPsec hooks, XDP/AF_XDP support, port redirection via `nfp_app_dev_get()`, and control-message handlers.
- Integration role: this is the runtime packet I/O engine for NFD3 hardware. Flower control messages eventually traverse the control queue handled here, while representor/port redirection uses parsed metadata `portid`.
- Risks:
  - Metadata prepend/parsing is ABI-sensitive; `meta_id` encoding order in `nfp_nfd3_prep_tx_meta()` must stay exactly aligned with firmware expectations.
  - RX path multiplexes normal traffic, control messages, redirect-to-repr traffic, XDP, and TLS/IPsec; subtle ordering bugs can affect ownership and DMA sync correctness.
  - Error recovery in TX maps/unmaps head and frags manually; ring bookkeeping correctness is critical under partial DMA failure.
- Study notes: follow the packet lifecycle in three lanes: normal skb TX/RX, control message TX/RX, and XDP/XSK zero-copy reuse.
