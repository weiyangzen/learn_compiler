# Research: sources/bpf-next/drivers/gpu/drm/xe/abi/guc_actions_slpc_abi.h

Source group: `group-001829-f6df0f6732c6`
Grouped report: `Docs/researches/groups/group-001829-f6df0f6732c6_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_actions_slpc_abi.h`
- Purpose: ABI for GuC SLPC shared memory layout and host-to-GuC SLPC/PC power-control actions.
- Important symbols: `SLPC_*` size/layout macros, enums for task/global state/parameters/events/power profiles, `struct slpc_task_state_data`, `struct slpc_shared_data_header`, `struct slpc_override_params`, `struct slpc_shared_data`, `GUC_ACTION_HOST2GUC_PC_SLPC_REQUEST`, `GUC_ACTION_HOST2GUC_SETUP_PC_GUCRC`.
- Dependencies/integration: pure firmware ABI header for SLPC and power-control messaging; consumed by xe GuC power-management code.
- Risks/study notes: the shared-data layout is cacheline/page-size sensitive and explicitly packed; override-parameter sizing math is nontrivial and should be validated carefully. One macro appears suspiciously named as `HOST2GUC_PC_SLPC_REQUEST_REQUEST_MSG_MIN_LEN` inside `HOST2GUC_PC_SLPC_REQUEST_MSG_MAX_LEN`, which is worth checking against the rest of the tree.
