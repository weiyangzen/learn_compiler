# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/action.h

Source group: `group-002571-e87d1257e303`
Grouped report: `Docs/researches/groups/group-002571-e87d1257e303_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/action.h`
- Purpose: central action-layer definitions for HWS steering. It describes how rule actions are represented in memory, how they map onto STC/WQE slots, and how action templates/setters are applied to generated GTA WQEs.
- Important symbols/configuration: `MLX5HWS_ACTION_MAX_STE` bounds action STEs per rule; `mlx5hws_action_stc_idx` and `mlx5hws_action_offset` define fixed STC/dataword placement; `mlx5hws_action_setter_flag` encodes action packing modes; `mlx5hws_action_template` stores per-stage setter callbacks plus action type array.
- Key structs: `mlx5hws_action` is a tagged union for many action kinds including modify-header, reformat, ASO, vport, destination array, sampler, insert/remove header, and range actions; `mlx5hws_actions_apply_data` carries WQE build state; `mlx5hws_actions_wqe_setter` holds function pointers for composing single/double/triple/hit/counter actions.
- Dependencies/integration: relies on pool chunks, send engine/WQE structs, context common resources, table types, and STC allocation helpers declared elsewhere. The inline setters explicitly consume `common_res->default_stc`.
- Risks: structure is tightly coupled to firmware-defined STC slot ordering and bit packing. `mlx5hws_action_apply_setter()` mutates control word bits directly (`num_of_actions << 29`), so any layout drift would silently corrupt programming. Jumbo vs non-jumbo handling is also hard-coded.
- Study notes: this file is the schema layer for the rest of action code. Follow `mlx5hws_action_template_process()`, STC alloc/free helpers, and default/shared STC lifecycle in implementation files to understand how these descriptors become hardware objects.
