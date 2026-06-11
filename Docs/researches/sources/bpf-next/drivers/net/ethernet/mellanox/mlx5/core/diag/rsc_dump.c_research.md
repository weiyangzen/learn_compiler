# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/rsc_dump.c

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/rsc_dump.c`
- Purpose: implements firmware resource-dump infrastructure: menu discovery, dump command construction, DMA-backed dump triggering, and dump iteration.
- Key symbols: `mlx5_rsc_dump_create/init/cleanup/destroy`; command helpers `mlx5_rsc_dump_cmd_create/destroy`; dump execution `mlx5_rsc_dump_next`; menu parsing `mlx5_rsc_dump_menu`.
- Dependencies/integration: depends on `RESOURCE_DUMP` register access, a protection domain + PA mkey, DMA-mapped pages, and firmware-provided menu records to map logical `mlx5_sgmt_type` to firmware segment types.
- Risks/study notes: unsupported segment types surface as `-EOPNOTSUPP`; menu parsing skips unrecognized names rather than failing; sequence-number mismatch after register access becomes `-EIO`; menu must be loaded successfully for later named dump requests to work.
