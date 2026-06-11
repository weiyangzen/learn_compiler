# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/resource.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/resource.h`
- Purpose: central resource-management API for display pipes, clocks, encoders, pool construction, topology edits, and validation.
- Important symbols: `resource_caps`, `resource_straps`, `resource_create_funcs`, pipe topology enum `pipe_type`, and many helpers for OTG/OPP/DPP acquisition, ODM/MPC slice updates, topology queries, clock resource mapping, scaling/audio setup, sync management, and DP test-harness resource overrides.
- Dependencies/integration: includes `core_types.h`, `core_status.h`, ASIC/SMU headers, and effectively coordinates all major hardware abstractions declared in neighboring headers.
- Risks/study notes: this is a control-plane hub with many topology mutations and implicit invariants; comments around pipe roles are valuable and worth studying first; several “find free pipe” helpers indicate resource reuse policy is performance-sensitive, not just functional.
