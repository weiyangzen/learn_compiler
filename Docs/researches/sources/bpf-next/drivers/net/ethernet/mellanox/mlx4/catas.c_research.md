# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/catas.c

Source group: `group-002548-3cf0ec5924ab`
Grouped report: `Docs/researches/groups/group-002548-3cf0ec5924ab_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/catas.c`
- Purpose: catastrophic/internal-error detection and reset handling for mlx4 devices.
- Important symbols/configuration: poll interval `MLX4_CATAS_POLL_INTERVAL`, module parameter `internal_err_reset`, reset helpers for PF/VF (`mlx4_reset_master`, `mlx4_reset_slave`), `mlx4_enter_error_state()`, timer callback `poll_catas()`, and single-thread workqueue setup in `mlx4_catas_init()`.
- Dependencies/integration: uses PCI config/MMIO access, command-reset helpers, crash-dump collection (`mlx4_crdump_collect()`), devlink restart flow, and completion wakeups for in-flight commands.
- Risks/study notes: the visible path intentionally `BUG_ON(1)` if reset fails while PCI is still online; detection is polling-based, so response is not immediate; slave reset depends on comm-channel bit synchronization and capability flags.
