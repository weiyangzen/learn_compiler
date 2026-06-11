# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_actions_slpc_abi.h

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_actions_slpc_abi.h`
- Purpose/integration: SLPC ABI layout and event definitions, including the shared data buffer layout, override parameter packing, task/global state enums, and the SLPC H2G request format.
- Key symbols/deps/risks: `struct slpc_shared_data`, `struct slpc_task_state_data`, `struct slpc_context_frequency_request`, and `struct slpc_optimized_strategies` define packed firmware-visible layouts; enums cover parameter IDs, media ratio modes, power profiles, and events. Visible study risk: `HOST2GUC_PC_SLPC_REQUEST_MSG_MAX_LEN` references `HOST2GUC_PC_SLPC_REQUEST_REQUEST_MSG_MIN_LEN`, which looks like a typo/undefined macro and is worth checking in build consumers.
