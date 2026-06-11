# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/neigh.c

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/neigh.c`
- Maintains representor neighbor tracking for encapsulation offloads. It owns a rhashtable of `mlx5e_neigh_hash_entry`, a linked list for periodic stats/used-value walks, a netevent notifier for ARP/ND updates and delay-probe-time changes, and work items that reconcile neighbor validity/MAC changes into flow reoffload decisions.
- Core correctness points are refcounted RCU-protected neighbor entries, `encap_lock` for attach/detach/update coordination, and per-neighbor lists of dependent encap entries. Risks: work items snapshot neighbor state under `n->lock` then act later, minimum sampling interval is tuned dynamically from neighbor parameters, and cleanup relies on flushing the workqueue before destroying tables.
