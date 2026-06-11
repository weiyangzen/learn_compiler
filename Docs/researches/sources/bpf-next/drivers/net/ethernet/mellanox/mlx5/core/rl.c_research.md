# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/rl.c

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/rl.c`
Purpose: packet-pacing/rate-limit table management plus generic scheduling-element command wrappers and QoS capability decoding.

Important symbols/configuration: `mlx5_qos_tsar_type_supported()` and `mlx5_qos_element_type_supported()` decode capability bitmasks; `mlx5_create/modify/destroy_scheduling_element_cmd()` wrap firmware scheduling commands; `mlx5_rl_table` usage is lazy/refcounted, storing deduplicated or dedicated rate-limit entries keyed by raw command payload plus UID.

Dependencies/integration: used by QoS code and any feature needing packet pacing; relies on device QoS capabilities, command mailboxes, and `dev->priv.rl_table`.

Risks: dedup semantics depend on raw payload equality and UID; `mlx5_rl_remove_rate_raw()` indexes directly with `index - 1` and assumes caller passes a valid nonzero hardware index; teardown force-clears any configured remaining rates.

Study notes: shared rates reuse a table slot by refcount; dedicated rates always consume a fresh slot; unlimited rate is reserved at hardware index 0 and never stored in the table.
