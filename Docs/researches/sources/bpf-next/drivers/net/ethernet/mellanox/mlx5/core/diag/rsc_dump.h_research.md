# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/rsc_dump.h

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/rsc_dump.h`
- Purpose: public interface for resource dump support inside mlx5.
- Key symbols: `MLX5_RSC_DUMP_ALL`, opaque structs `mlx5_rsc_dump` / `mlx5_rsc_dump_cmd`, lifecycle and iteration APIs.
- Dependencies/integration: bridges core/en health code and other dump consumers to the resource-dump subsystem.
- Risks/study notes: callers must provide pages and manage iteration via `mlx5_rsc_dump_next`; header does not hide that the subsystem may be absent (`ERR`/`NULL` checks are required).
