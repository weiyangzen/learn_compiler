# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine_group_types.h

Source group: `group-001838-c521ed12b5f3`
Grouped report: `Docs/researches/groups/group-001838-c521ed12b5f3_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine_group_types.h`
- Purpose: type definitions for engine-group execution mode and group state.
- Important symbols/configuration: `enum xe_hw_engine_group_execution_mode` and `struct xe_hw_engine_group` with `exec_queue_list`, `resume_work`, `resume_wq`, `mode_sem`, and `cur_mode`.
- Dependencies/integration: owned by `xe_hw_engine` instances via `hw_engine_group` pointer and by group-management code.
- Study notes: comment explains grouping rationale: shared hardware resources can stall peer engines during page faults.
