# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/fs_ttc.h

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/fs_ttc.h`
- Purpose: public TTC enums, parameter block, and APIs.
- Key symbols: `enum mlx5_traffic_types`, `enum mlx5_tunnel_types`, `struct mlx5_ttc_rule`, `struct ttc_params`, TTC create/destroy and forwarding APIs, tunnel helpers, and decrypted-ESP type predicate.
- Dependencies/integration/risks: this header defines the traffic-type numbering consumed across TTC, port-selection, and IPsec code, so enum stability matters for array indexing and bitmap sizing.
