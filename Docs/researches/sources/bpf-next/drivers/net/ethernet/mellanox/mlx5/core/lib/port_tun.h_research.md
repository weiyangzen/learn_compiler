# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/port_tun.h

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/port_tun.h`
- Purpose: data structure and API for tunnel entropy reference management.
- Key symbols: `struct mlx5_tun_entropy` with counters, enabled flag, and mutex; `mlx5_init_port_tun_entropy`, `mlx5_tun_entropy_refcount_inc/dec`.
- Dependencies/integration: used by encapsulation/reformat code that needs coordinated entropy toggling.
- Risks: callers must pair inc/dec correctly by reformat type or counters drift.
- Study notes: the structure tracks aggregate policy, not per-rule objects.
