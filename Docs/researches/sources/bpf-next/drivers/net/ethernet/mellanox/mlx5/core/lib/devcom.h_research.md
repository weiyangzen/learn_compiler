# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/devcom.h

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/devcom.h`
- Purpose: public devcom types and APIs.
- Key symbols: `union mlx5_devcom_match_key`, `struct mlx5_devcom_match_attr`, component enum (`ESW_OFFLOADS`, `MPV`, `HCA_PORTS`, `SD_GROUP`, `SHARED_CLOCK`), event-handler typedef, registration/event/peer-iteration helpers, and convenience `for_each_peer_entry` macros.
- Dependencies/integration/risks: component matching includes optional network namespace via `MLX5_DEVCOM_MATCH_FLAGS_NS`; consumers must obey the begin/end locking protocol around peer iteration.
