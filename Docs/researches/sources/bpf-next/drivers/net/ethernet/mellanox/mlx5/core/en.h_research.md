# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en.h

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en.h`
- Purpose: central header for the Ethernet datapath/control-plane implementation, defining constants, queue/channel/priv structs, state bits, feature flags, and a large API surface.
- Key symbols: MTU/WQE/stride/macros; core structs `mlx5e_params`, `mlx5e_cq`, `mlx5e_txqsq`, `mlx5e_xdpsq`, `mlx5e_icosq`, `mlx5e_rq`, `mlx5e_channel`, `mlx5e_channels`, `mlx5e_priv`, `mlx5e_profile`; many inline helpers such as `mlx5e_get_max_num_channels`, `mlx5e_get_max_sq_wqebbs`, `mlx5e_tx_mpwqe_supported`.
- Dependencies/integration: this is the shared contract for most `en/` code and touches netdev, XDP, page pools, devlink reporters, DCB, PTP, TLS/IPsec/PSP, flow steering, queue moderation, and hardware mlx5 objects.
- Risks/study notes: many enums must stay in sync with external string arrays/reporters; several limits are documented as “theoretical maximums” for static allocation correctness; the header mixes datapath layout and control interfaces, so ABI/offset stability matters for code using embedded structs or flexible arrays.
