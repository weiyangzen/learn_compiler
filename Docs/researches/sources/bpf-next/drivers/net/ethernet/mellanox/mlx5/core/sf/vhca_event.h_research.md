# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/vhca_event.h

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/vhca_event.h`
Purpose: VHCA event public interface and stubs.

Important symbols/configuration: defines `struct mlx5_vhca_state_event`, capability predicate `mlx5_vhca_event_supported()`, lifecycle APIs, notifier registration, and workqueue enqueue/flush helpers when `CONFIG_MLX5_SF` is enabled.

Dependencies/integration: used throughout SF code and core bring-up.

Risks: most APIs vanish entirely in the `#else` path except a few stubs, so callers must rely on the header’s conditional surface.

Study notes: support predicate uses `MLX5_CAP_GEN_MAX(dev, vhca_state)`, not a compile-time constant alone.
