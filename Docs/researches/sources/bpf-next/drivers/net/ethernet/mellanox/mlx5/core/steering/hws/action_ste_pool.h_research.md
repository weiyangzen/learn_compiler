# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/action_ste_pool.h

Source group: `group-002571-e87d1257e303`
Grouped report: `Docs/researches/groups/group-002571-e87d1257e303_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/action_ste_pool.h`
- Purpose: public interface and data model for the action STE pool subsystem.
- Important configuration: log-size growth knobs (`INIT_LOG_SZ`, `STEP_LOG_SZ`, `MAX_LOG_SZ`) and cleanup/expiry intervals are defined here, making this header the sizing policy surface for action STE tables.
- Key structs: `mlx5hws_action_ste_table` couples a pool, its RX/TX RTC ids, and a jump STC; `mlx5hws_action_ste_pool_element` groups tables by optimization mode and tracks largest table size seen; `mlx5hws_action_ste_pool` wraps a mutex plus one element per optimization mode; `mlx5hws_action_ste_chunk` is the rule-facing allocation record.
- Dependencies/integration: depends on `mlx5hws_pool`, context, list, mutex, and `mlx5hws_pool_optimize` types from other headers. The comment documents that callers must pre-fill `chunk->ste.order` before allocation.
- Risks: API correctness relies on callers supplying the correct order and later freeing through the returned `action_tbl`; there is no extra validation surface in the header.
- Study notes: read this before `action_ste_pool.c`; it makes the three-level ownership model clear: context queue pool -> optimization bucket -> action STE table -> chunk.
