# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/fw_tracer.c

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/fw_tracer.c`
- Purpose: full firmware tracer implementation: capability query, ownership negotiation, trace buffer/mkey setup, strings DB loading, event parsing, tracepoint emission, saved-trace export, and reload/recovery handling.
- Key symbols: capability/setup path (`mlx5_query_mtrc_caps`, `mlx5_fw_tracer_create_log_buf`, `mlx5_fw_tracer_create_mkey`, `mlx5_fw_tracer_start`); parsing path (`poll_trace`, `mlx5_tracer_handle_*`, `mlx5_fw_tracer_handle_traces`); lifecycle (`create/init/cleanup/destroy/reload`); notifier `fw_tracer_event`.
- Dependencies/integration: depends on tracer-related firmware registers (`MTRC_CAP/CONF/CTRL/STDB`), EQ notifier registration, dedicated workqueue, kernel tracepoint `trace_mlx5_fw`, devlink fmsg export, and DMA-backed trace buffer mapped through an mkey.
- Risks/study notes: concurrency is nontrivial and split across work items plus `state_lock`; string-format parsing mutates `%llx` into `%x%x` and validates specifiers defensively, but malformed firmware strings still route to `BAD_FORMAT`; missed/overwritten blocks are detected heuristically via timestamps; ownership loss/reacquisition is first-class.
