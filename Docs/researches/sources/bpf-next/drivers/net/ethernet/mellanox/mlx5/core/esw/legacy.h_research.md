# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/legacy.h

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/legacy.h`
Purpose: minimal public interface for legacy-mode enable/disable, vport ACL lifecycle, and drop-stats query. It also defines `MLX5_LEGACY_SRIOV_VPORT_EVENTS`; study note is that the macro duplication with `legacy.c` is a maintenance smell if values ever diverge.
