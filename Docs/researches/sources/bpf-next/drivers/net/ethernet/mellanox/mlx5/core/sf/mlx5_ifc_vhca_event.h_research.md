# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/mlx5_ifc_vhca_event.h

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/mlx5_ifc_vhca_event.h`
Purpose: local IFC schema definitions for VHCA state command input/output layouts.

Important symbols/configuration: enumerated VHCA states (`INVALID`, `ALLOCATED`, `ACTIVE`, `IN_USE`, `TEARDOWN_REQUEST`); bitfield structs for query/modify VHCA state commands and field-select masks.

Dependencies/integration: consumed by `sf/vhca_event.c` and likely any code building `MLX5_SET/GET` accesses for VHCA state.

Risks: ABI-critical; field widths/order must match firmware exactly.

Study notes: `sw_function_id` and `arm_change_event` are the key programmable fields.
