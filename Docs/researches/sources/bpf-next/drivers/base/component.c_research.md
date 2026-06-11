# Research: sources/bpf-next/drivers/base/component.c

Source group: `group-001053-fa998e4598dd`
Grouped report: `Docs/researches/groups/group-001053-fa998e4598dd_research.md`

## `sources/bpf-next/drivers/base/component.c`

- Purpose: generic “aggregate device” framework for composing multiple component devices into one higher-level driver. Typical use case is SoC subsystems spread across several independently-probed blocks.
- Important symbols:
  - Core structs: `component`, `aggregate_device`, `component_match`, `component_match_array`.
  - Matching API: `component_match_add_release()`, `component_match_add_typed()`, internal `__component_match_add()`, and common comparators like `component_compare_of()`, `component_compare_dev()`, `component_compare_dev_name()`.
  - Aggregate lifecycle: `component_master_add_with_match()`, `component_master_del()`, `component_master_is_bound()`.
  - Component lifecycle: `component_add()`, `component_add_typed()`, `component_del()`.
  - Bind orchestration: `try_to_bring_up_aggregate_device()`, `component_bind_all()`, `component_unbind_all()`, `component_bind()`, `component_unbind()`.
  - Debug support under `CONFIG_DEBUG_FS`: per-aggregate status files under `debugfs/device_component`.
- Dependencies/configuration: uses device core, devres, global mutex/list management, optional OF node comparison helpers, and optional `CONFIG_DEBUG_FS`.
- Integration role: sits above normal probe order and below subsystem-specific aggregate drivers. Components register from their own probe paths; the master registers a match list and gets bound once all required components appear.
- Risks:
  - Matching is global and mutex-serialized; duplicate matches are tracked but still attach shared components to an aggregate, so caller expectations around duplicate entries matter.
  - Bind rollback is split across parent devres groups and per-component devres groups; mistakes in future changes can leak resources or over-release.
  - `component_del()` tears down the whole aggregate if the removed component was attached, so component disappearance has wide effects.
  - Matching arrays are manually reallocated and devm-owned; callers must treat `matchptr` as potentially becoming `ERR_PTR`.
- Study notes: understand two phases separately: discovery (`component_match_*`, `find_components`) and runtime bind/unbind (`component_bind_all`/`unbind_all`). The framework does not manage suspend/resume dependencies; the header comment points callers to device links for that.
