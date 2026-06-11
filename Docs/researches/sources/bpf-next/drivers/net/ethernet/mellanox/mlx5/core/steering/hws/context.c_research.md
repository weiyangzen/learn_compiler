# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/context.c

Source group: `group-002571-e87d1257e303`
Grouped report: `Docs/researches/groups/group-002571-e87d1257e303_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/context.c`
- Purpose: context bring-up/teardown for HWS steering, including capability checks, PD allocation, caches/pools, send queues, action STE pools, vport state, and debugfs.
- Capability gating: `hws_context_check_hws_supp()` rejects missing WQE-based update, non-eswitch-manager ports, insufficient reparse support, missing 8DW STE format, missing required RTC update modes, or missing SELECT definer support. Success sets `MLX5HWS_CONTEXT_FLAG_HWS_SUPPORT`.
- Initialization order: query caps and init vports happen before HWS setup. HWS setup allocates a private PD, initializes pattern/definer/STC pools, marks BWC support, opens send queues, initializes action STE pools, and sets up table tracking.
- Reparse behavior: `mlx5hws_context_cap_dynamic_reparse()` and `mlx5hws_context_get_reparse_mode()` abstract whether the driver can use per-STC reparse (`NEVER` at RTC level) versus conservative always-reparse.
- Dependencies/integration: consumes `mlx5hws_cmd_query_caps`, vport init/uninit, pool/cache init, send queue open/close, action STE pool init/uninit, and debug dump setup. It owns the global `ctrl_lock` and peer context xarray used by definer source-GVMI logic.
- Risks: flags indicate capability modes, but this file currently always sets `BWC_SUPPORT` and not `NATIVE_SUPPORT`; downstream behavior depends on those flags. Partial-init unwind paths are explicit and must stay in sync with future additions.
- Study notes: this is the subsystem root object. Understanding `mlx5hws_context_open()` clarifies where almost every other resource is owned.
