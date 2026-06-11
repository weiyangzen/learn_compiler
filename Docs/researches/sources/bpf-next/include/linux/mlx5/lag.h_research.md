# Research: sources/bpf-next/include/linux/mlx5/lag.h

Source group: `group-003785-dbb7fdc68081`
Grouped report: `Docs/researches/groups/group-003785-dbb7fdc68081_research.md`

## `sources/bpf-next/include/linux/mlx5/lag.h`
- Purpose: narrow public header for mlx5 LAG demux flow-table operations.
- Important symbols/configuration: `mlx5_lag_demux_init()`, `mlx5_lag_demux_cleanup()`, `mlx5_lag_demux_rule_add()`, `mlx5_lag_demux_rule_del()`, and `mlx5_lag_get_dev_seq()`.
- Dependencies: only `linux/types.h` plus forward declarations for `mlx5_core_dev`, `mlx5_flow_table`, and `mlx5_flow_table_attr`.
- Integration role: exposes the minimum API needed for callers to create and manage LAG demultiplexing rules, with flow-table attributes passed in from the steering layer.
- Risks: this header carries no visible lifetime, locking, or ownership detail, so correct sequencing depends entirely on implementations elsewhere. The API shape suggests stateful setup/teardown discipline around rule programming.
- Study notes: pair this with `fs.h` and `driver.h` when studying LAG, because this file only exposes the top-level hooks and not the underlying steering mechanics.
