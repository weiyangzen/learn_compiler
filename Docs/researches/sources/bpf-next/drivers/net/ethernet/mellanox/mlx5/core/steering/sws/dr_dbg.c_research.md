# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_dbg.c

Source group: `group-002573-6cb0461dc2ae`
Grouped report: `Docs/researches/groups/group-002573-6cb0461dc2ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_dbg.c`
- Purpose: exports an FDB steering dump via debugfs by walking domains, tables, matchers, rules, and actions and serializing them into record-oriented text.
- Important symbols: dump record enums (`DR_DUMP_REC_TYPE_*`), buffered dump staging via `mlx5dr_dbg_dump_data_*`, object registration hooks (`mlx5dr_dbg_tbl_add/del`, `mlx5dr_dbg_rule_add/del`), and seq_file ops (`dr_dump_*`).
- Dependencies: debugfs, seq_file, kernel hex helpers, domain/table/matcher/rule/action structures, ICM address helpers.
- Integration role: diagnostic visibility layer for the SWS steering graph and its compiled STE/action state.
- Risks: dump generation can be large and memory-heavy (`64 MiB` buffers chained as needed); output format is ad hoc and consumers depend on stable record ids/field order; only FDB domains are supported.
- Study notes: `dr_dump_rule_action_mem()` is the best map from in-memory action objects to the debug format; `dr_dump_domain_all()` holds both domain and debug mutexes during traversal.
