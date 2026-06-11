# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/smfs.h

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/smfs.h`
- Purpose: declaration header for the SMFS wrapper layer.
- Key symbols: matcher/table/action/rule wrapper prototypes.
- Dependencies/integration: includes software steering headers directly.
- Risks: exposes direct dependence on DR types to users of this wrapper.
- Study notes: keep in mind this is not a stable public API; it mirrors `mlx5dr` closely.
