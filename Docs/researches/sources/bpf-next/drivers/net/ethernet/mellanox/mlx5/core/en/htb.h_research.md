# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/htb.h

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/htb.h`
- Public HTB interface for the `en` layer: leaf enumeration, current leaf count, classid→TXQ lookup, TC HTB operations, and allocator/init/cleanup entry points. `MLX5E_QOS_MAX_LEAF_NODES` hard-caps software-visible leaves at 256.
- Integration role is narrow: this is the contract consumed by `qos.c` and callers handling `tc_htb_qopt_offload`. Study note: it exposes operational APIs but hides `struct mlx5e_htb` internals, so lifecycle/locking expectations must be learned from `htb.c`.
