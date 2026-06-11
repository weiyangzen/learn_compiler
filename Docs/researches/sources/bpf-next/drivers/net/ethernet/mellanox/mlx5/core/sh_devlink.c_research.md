# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sh_devlink.c

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sh_devlink.c`
Purpose: shared-devlink attachment for PFs, keyed by serial/VPD identity.

Important symbols/configuration: `mlx5_shd_init()` reads PCI VPD, prefers keyword `"V3"` and falls back to standard serial-number keyword, trims trailing spaces, then calls `devlink_shd_get()` with empty `devlink_ops`; `mlx5_shd_uninit()` drops the shared instance.

Dependencies/integration: PCI VPD helpers, shared devlink API, PF detection.

Risks: no shared-devlink object is created if VPD is absent or lacks usable serial data; since ops are empty, this file only establishes identity/sharing, not behavior.

Study notes: the 2025 copyright and `devlink_shd_get/put` usage make this file notably newer than most of the subset.
