# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/fs_tracepoint.h

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/fs_tracepoint.h`
- Purpose: tracepoint definitions for flow table/group/FTE/rule lifecycle in mlx5 flow steering.
- Key symbols: events `mlx5_fs_add_ft`, `mlx5_fs_del_ft`, `mlx5_fs_add_fg`, `mlx5_fs_del_fg`, `mlx5_fs_set_fte`, `mlx5_fs_del_fte`, `mlx5_fs_add_rule`, `mlx5_fs_del_rule`; `ACTION_FLAGS` translates firmware action bits.
- Dependencies/integration: depends on `../fs_core.h`, helper printers from `fs_tracepoint.c`, and many internal flow steering structs.
- Risks/study notes: trace payloads copy sizable match arrays into entries; event content is rich enough for postmortem rule reconstruction, but correctness depends on struct field layouts matching IFC expectations.
