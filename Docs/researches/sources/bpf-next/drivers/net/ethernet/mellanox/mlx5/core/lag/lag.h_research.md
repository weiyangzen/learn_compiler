# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/lag.h

Source group: `group-002567-ec43e42d25d7`
Grouped report: `Docs/researches/groups/group-002567-ec43e42d25d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/lag.h`
- Purpose: declarations, flags, enums, and inline helpers for the LAG subsystem.
- Important symbols: `enum mlx5_lag_mode`, `struct lag_func`, `struct lag_tracker`, `struct mlx5_lag`, xarray master mark `MLX5_LAG_XA_MARK_MASTER`, readiness and support helpers, and iteration macros `mlx5_ldev_for_each` / `_reverse`.
- Dependencies: debugfs, xarray, public mlx5 flow-steering headers, and internal submodule headers `mp.h`, `port_sel.h`, `mpesw.h`.
- Integration role: defines the shared state manipulated by `lag.c`, `debugfs.c`, and other LAG-aware subsystems. Inline helpers abstract xarray lookups, support checks, active-state checks, and device-index translations.
- Risks: iteration macros hide nontrivial control flow and depend on helper return conventions; misuse could skip entries or run past expected bounds. `struct mlx5_lag` is large and multi-role, mixing workqueues, flow tables, xarrays, and policy state.
- Study notes: keep the distinction clear between xarray index, device index (`mlx5_get_dev_index`), and logical LAG sequence number. That distinction explains much of the surrounding code.
