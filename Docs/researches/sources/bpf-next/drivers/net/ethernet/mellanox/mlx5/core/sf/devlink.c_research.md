# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/devlink.c

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/devlink.c`
Purpose: devlink-facing scalable function manager. It creates/deletes SF devlink ports, maps user attributes to hardware SF IDs, manages function activation/deactivation, and tracks hardware state transitions.

Important symbols/configuration: `struct mlx5_sf` is the per-port state object; `mlx5_sf_table` stores function-ID lookup xarray plus `sf_state_lock`; `mlx5_devlink_sf_port_new/del` implement port lifecycle; `mlx5_devlink_sf_port_fn_state_get/set` map devlink function state to VHCA state; notifier handlers update state on VHCA and eswitch mode changes.

Dependencies/integration: requires eswitch manager mode, switchdev mode, SF hardware table support, VHCA events, devlink-port/vport helpers, and SF HCA command wrappers.

Risks: deletion path has subtle deferred-free behavior because a disabled SF may still be attached remotely; state machine only accepts a small set of transitions via `mlx5_sf_state_update_check()`; external-controller support is explicitly limited to ECPF eswitch manager devices.

Study notes: user-provided `sfnum` is mandatory and uniqueness is enforced by hardware-table allocation; activation can preconfigure default max IO EQs for the vport before enabling the SF HCA.
