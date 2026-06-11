# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_debugfs_params.c

Source group: `group-001688-f346631be8c1`
Grouped report: `Docs/researches/groups/group-001688-f346631be8c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_debugfs_params.c`
- Purpose: exposes module/runtime parameters under debugfs and provides generic typed read/write handlers.
- Important symbols: `i915_debugfs_params()`, typed fops for `int`, `unsigned int`, `char *`, `_i915_param_create_file` macro, `notify_guc()`, and `GET_I915` container macro.
- Dependencies/integration: `i915_params` definition/macro expansion, debugfs, GuC policy update path, and file-name-based special handling for the `"reset"` parameter.
- Risks: writes mutate live driver params; `char *` writes replace strings dynamically; `"reset"` has side effects into GuC global policy and may roll back on failure. `debugfs_create_file_unsafe()` is used for typed nodes.
- Study notes: parameter directory generation is macro-driven from `I915_PARAMS_FOR_EACH`.
