# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec_rxtx.h

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec_rxtx.h`
- Purpose: public datapath header for IPsec TX/RX offload helpers and metadata interpretation.
- Important symbols: metadata macros decode CQE FT metadata into marker/syndrome/object ID; `struct mlx5e_accel_tx_ipsec_state` carries trailer sizing and XFRM references for TX; inline helpers gate checksum/GSO behavior.
- Dependencies: XFRM, skb, mlx5 WQE and CQE types.
- Integration role: lets generic TX/RX code detect IPsec flows and invoke the proper accel helpers.
- Risks: metadata format is ABI-like within the driver and depends on register encoding matching flow-steering setup; feature-check helper disables checksum/GSO for software IPsec or unsupported inner protocols.
- Study notes: `mlx5e_ipsec_txwqe_build_eseg_csum()` is the key place where IPsec-specific checksum offload semantics are layered onto generic TX WQE preparation.
