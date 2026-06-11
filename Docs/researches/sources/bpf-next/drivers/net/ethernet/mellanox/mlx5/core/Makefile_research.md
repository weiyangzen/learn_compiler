# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/Makefile

Source group: `group-002553-d8f0150e1c13`
Grouped report: `Docs/researches/groups/group-002553-d8f0150e1c13_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/Makefile`
- Purpose: object composition for `mlx5_core` and `mlx5_dpll`, mapping Kconfig options to compiled source files.
- Important symbols/configuration: `mlx5_core-y` holds always-on core objects such as `cmd.o`, `eq.o`, `cq.o`, `mr.o`, `vport.o`, `sriov.o`, `devlink.o`, diagnostics, and shared libs. Feature-conditioned expansions add Ethernet (`CONFIG_MLX5_CORE_EN`), eswitch, TC action pipeline, steering backends (`steering/sws/*`, `steering/hws/*`), crypto accelerators, IPoIB, SF support, and DPLL. `subdir-ccflags-y += -I$(src)` exposes local headers across subdirectories.
- Dependencies: directly mirrors Kconfig symbols; some blocks use `ifneq ($(CONFIG_...),)` to include objects only when the symbol exists at all, not just when it is `y`.
- Integration role: reveals subsystem boundaries and linkage strategy. Notably, most optional functionality still links into a single `mlx5_core.o` aggregate rather than separate per-feature modules, while `mlx5_dpll` is split out.
- Risks: feature interactions are nontrivial; for example `CONFIG_MLX5_CLS_ACT` pulls a large TC action tree, and `CONFIG_MLX5_TC_CT` further fans out into steering-specific implementations. Object inclusion order can matter for shared helpers and tracepoints.
- Study notes: use this file as the roadmap for codebase traversal. It shows the major architectural buckets: core command/device plumbing, netdev, eswitch/TC, steering backends, accelerators, and subfunction support.
