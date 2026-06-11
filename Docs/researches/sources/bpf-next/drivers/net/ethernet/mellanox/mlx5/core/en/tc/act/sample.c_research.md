# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/sample.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/sample.c`
- `Purpose:` Parses TC sample actions into mlx5-specific sample attributes.
- `Key symbols:` `tc_act_parse_sample()`, `mlx5e_tc_act_sample_is_multi_table()`, `mlx5e_tc_act_sample`.
- `Dependencies / integration:` Marks flow as `SAMPLE`, stores `rate/group_num/trunc_size`, and decides whether multi-table handling is required based on `reg_c_preserve` or decap.
- `Risks / study notes:` The parser only records intent; the real translation happens in `tc/sample.c`.
