# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/sample.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/sample.c`
- `Purpose:` Implements actual TC sample offload translation using sampler objects, restore metadata, termination/default tables, optional post-action tables, and restore rules.
- `Key symbols:` `struct mlx5e_tc_psample`, `struct mlx5e_sampler`, `struct mlx5e_sample_restore`, `mlx5e_tc_sample_offload()/unoffload()`, `mlx5e_tc_sample_init()/cleanup()`, `mlx5e_tc_sample_skb()`.
- `Dependencies / integration:` Requires eswitch FDB sampler general objects, mapping infrastructure (`reg_c0_obj_pool`), restore rules, post-action support, and per-vport default tables when `reg_c_preserve` is unavailable. The long comment accurately documents the HW pipeline decomposition.
- `Risks / study notes:` Offload teardown order is explicitly constrained to avoid FW syndromes. Restore objects bundle sampling metadata plus tunnel ID, so restore/register handling is central to correctness.
