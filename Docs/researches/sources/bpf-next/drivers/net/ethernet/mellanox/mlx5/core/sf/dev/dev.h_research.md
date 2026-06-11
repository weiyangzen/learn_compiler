# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/dev/dev.h

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/dev/dev.h`
Purpose: public SF auxiliary-device declarations and compile-time stubs.

Important symbols/configuration: `struct mlx5_sf_dev` stores auxiliary device wrapper, parent/child mdev pointers, BAR base, `sfnum`, and function ID; exported create/destroy/notifier APIs are no-ops when `CONFIG_MLX5_SF` is off.

Dependencies/integration: included by SF device driver, tracepoints, and SF devlink code.

Risks: none beyond config-dependent API disappearance.

Study notes: this header defines the object the auxiliary bus passes into the SF probe/remove driver.
