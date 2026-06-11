# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/mlx5_core.h

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/mlx5_core.h`
- Purpose: central internal header for mlx5 core, exposing logging macros, common structs, core prototypes, capability helpers, and many subsystem interfaces.
- Key symbols: logging macros (`mlx5_core_dbg/err/warn/info`), VHCA access structs, `mlx5_flexible_inlen`, core lifecycle prototypes, feature helpers (`mlx5_core_is_sf`, `mlx5_pcie_cong_event_supported`, `mlx5_sriov_is_enabled`, many port and command prototypes).
- Dependencies/integration: this is the internal dependency hub for the entire subset; many files include it for `struct mlx5_core_dev` access and subsystem APIs.
- Risks: header breadth increases coupling; macro-heavy API means silent semantic dependencies, especially around caps and logging. `mlx5_flexible_inlen()` is one of the few explicit overflow defenses.
- Study notes: use this header to map where fields on `struct mlx5_core_dev` are consumed indirectly, but actual struct definition is elsewhere.
