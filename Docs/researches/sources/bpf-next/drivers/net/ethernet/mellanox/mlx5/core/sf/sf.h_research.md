# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/sf.h

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/sf.h`
Purpose: public-facing SF manager API with Kconfig stubs.

Important symbols/configuration: exposes SF hardware table, notifiers, devlink port operations, and table-empty checks when `CONFIG_MLX5_SF_MANAGER` is enabled.

Dependencies/integration: lets core init/uninit paths call SF manager hooks unconditionally.

Risks: behavior disappears behind config stubs.

Study notes: this header is the bridge from core bring-up to the SF manager subsystem.
