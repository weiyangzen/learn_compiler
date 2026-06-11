# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/action_ste_pool.c

Source group: `group-002571-e87d1257e303`
Grouped report: `Docs/researches/groups/group-002571-e87d1257e303_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/action_ste_pool.c`
- Purpose: runtime allocator and garbage collector for action STE tables. It provisions STE pools, binds them to RTCs/STCs, and hands out chunks to rules.
- Important flow: `hws_action_ste_table_alloc()` grows table size geometrically from `INIT_LOG_SZ` toward `MAX_LOG_SZ`, creates a buddy-backed STE pool, two RTCs (RX/TX), and a jump-to-STE-table STC, then links the table into an `available` list.
- Pool topology: one `mlx5hws_action_ste_pool` per queue, with three optimization classes chosen by `hws_action_ste_choose_elem()` for RX+TX, RX-only, or TX-only use. This avoids wasting mirrored STE space for one-sided rules.
- Cleanup path: delayed work `hws_action_ste_pool_cleanup()` scans all queues and optimization buckets, collects stale fully-allocated tables that have been unused longer than `MLX5HWS_ACTION_STE_POOL_EXPIRE_SECONDS`, destroys them, then reschedules itself.
- Dependencies/integration: uses `mlx5hws_pool_*`, `mlx5hws_cmd_rtc_create/destroy`, `mlx5hws_action_alloc_single_stc/free_single_stc`, jiffies/time helpers, delayed work, and the context’s global STC pool/caps.
- Risks: naming and list semantics are subtle: allocation moves a table to `full` when `mlx5hws_pool_empty()` is true, so “full” here means no free STE chunks left. Cleanup only scans `available`, so stale full tables are retained until at least one chunk is freed back. Concurrency is serialized by one mutex per queue pool; the design assumes low contention.
