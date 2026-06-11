# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/vlan.h

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/vlan.h`
- `Purpose:` VLAN action helper declarations.
- `Key symbols:` push/pop/rewrite helper prototypes.
- `Dependencies / integration:` Used by mirred parsing and VLAN rewrite code.
- `Risks / study notes:` Rewrite helper operates through mod-header infrastructure, not native VLAN action bits.
