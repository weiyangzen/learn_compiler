# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec_fs.c

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec_fs.c`
- Purpose: builds and manages mlx5 flow-steering pipelines for IPsec RX/TX SA rules and policy rules, including tunnel/transport packet reformat, metadata tagging, counters, miss handling, and RoCE/eswitch integration.
- Important symbols: `mlx5e_accel_ipsec_fs_add_rule()/del_rule()/modify()` install SA flows; `mlx5e_accel_ipsec_fs_add_pol()/del_pol()` install policy flows; `rx_create()/tx_create()` allocate the RX/TX FT topologies; helpers like `setup_modify_header()` and `setup_pkt_reformat()` translate XFRM attrs into hardware actions.
- Dependencies: mlx5 flow tables/groups/chains, eswitch helpers, RoCE IPsec bridge helpers, packet reformat and modify-header APIs, counters, metadata register conventions, and per-direction/per-type capability checks from `ipsec.h`.
- Integration role: this is the real hardware steering implementation beneath the XFRM-facing control plane. It decides how decrypted/encrypted traffic and policy decisions move through mlx5 namespaces.
- Risks: very high complexity and many coupled invariants: metadata register usage, refcounted FT lifetime, special switchdev/FDB paths, tunnel encap blocking, and staged create/destroy error unwinds. A visible bug risk is address-mask handling in `setup_fte_addr6()`, where source/destination mask copies appear swapped.
- Study notes: RX pipeline comment documents the packet-offload graph and is worth following closely; policy priority support switches the design from a single FT to chains-based tables; packet offload temporarily blocks TC offload to avoid steering conflicts.
