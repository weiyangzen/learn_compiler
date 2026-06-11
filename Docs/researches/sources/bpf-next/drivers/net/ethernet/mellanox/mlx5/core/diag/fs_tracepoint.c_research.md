# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/fs_tracepoint.c

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/fs_tracepoint.c`
- Purpose: helper-side formatting for flow steering tracepoints, turning match criteria and destinations into human-readable trace strings.
- Key symbols: mask/value extraction macros; `parse_fs_hdrs` for outer/misc/inner headers; `parse_fs_dst` for destination decoding; `EXPORT_TRACEPOINT_SYMBOL(...)` for FS events.
- Dependencies/integration: relies heavily on mlx5 IFC access macros (`MLX5_GET`, `MLX5_ADDR_OF`) and flow-destination enums; consumed by `fs_tracepoint.h` trace definitions.
- Risks/study notes: formatting only prints fields whose mask bits are set; IPv6 printing requires full-one masks; destination switch has no explicit default branch, so unsupported types yield empty strings.
