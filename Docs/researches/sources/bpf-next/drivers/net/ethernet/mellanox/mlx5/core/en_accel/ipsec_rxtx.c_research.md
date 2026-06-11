# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec_rxtx.c

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec_rxtx.c`
- Purpose: datapath helpers for IPsec TX/RX packet handling around the generic mlx5e send/receive path.
- Important symbols: `mlx5e_ipsec_handle_tx_skb()` validates offloaded skb state, trims software trailer for non-GSO, sets IV, and prepares per-packet TX state; `mlx5e_ipsec_tx_build_eseg()` programs WQE metadata/trailer flags; `mlx5e_ipsec_offload_handle_rx_skb()` converts CQE metadata back into an XFRM `sec_path`.
- Dependencies: XFRM offload metadata, ESP helpers, skb header helpers, mlx5 WQE eth-seg fields, and SA lookup via `ipsec->sadb`.
- Integration role: fast-path bridge between mlx5 completion/WQE metadata and Linux IPsec stack semantics.
- Risks: assumes exactly one security association in `sec_path`; failures drop skbs and increment SW stats; RX path must clear/reset secpath on lookup miss to avoid later invalid dereference.
- Study notes: TX SWP programming differs by transport, tunnel, and “tunnel over transport” cases; IV insertion writes directly into the ESP IV field in skb data.
