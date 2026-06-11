# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/eq.h

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/eq.h`
- Purpose: declarations and small helpers for EQ/CQ infrastructure.
- Key symbols: `struct mlx5_eq`, `mlx5_eq_async`, `mlx5_eq_comp`, `mlx5_eq_tasklet`, `mlx5_cq_table`; inline helpers `eq_get_size()`, `get_eqe()`, `next_eqe_sw()`, and `eq_update_ci()` encode owner-bit handling and doorbell update format.
- Dependencies/integration/risks: ABI-adjacent to hardware EQE layout and doorbell semantics; consumers must respect owner-bit logic and write ordering when acknowledging/arming EQs.
