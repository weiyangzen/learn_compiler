# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/params.h

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/params.h`
- Public declarations for the parameter engine: option structs (`mlx5e_xsk_param`, `mlx5e_rq_opt_param`), fully built CQ/RQ/SQ/channel parameter structs, and calculation/build helper prototypes.
- ABI-relevant notes live here too: callers depend on these structs containing firmware command buffers (`cqc`, `rqc`, `sqc`) and computed host metadata (`wq`, frag info, stop room). The inline helpers `mlx5e_params_print_info()` and `mlx5e_rqo_xsk_param()` are convenience wrappers around the larger sizing logic.
