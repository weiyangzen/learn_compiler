# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/sample.h

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/sample.h`
- `Purpose:` Declaration for sample-action multi-table test helper.
- `Key symbols:` `mlx5e_tc_act_sample_is_multi_table()`.
- `Dependencies / integration:` Used by both the parser and sample-offload implementation.
- `Risks / study notes:` Capability gating here affects whether post-action tables or per-vport default tables are used later.
