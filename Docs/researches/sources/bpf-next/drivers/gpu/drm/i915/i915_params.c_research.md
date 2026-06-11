# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_params.c

Source group: `group-001690-b3676bad382f`
Grouped report: `Docs/researches/groups/group-001690-b3676bad382f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_params.c`
Purpose: defines i915 module parameters, their sysfs exposure, and helpers to print/copy/free parameter structs. Key symbols: `i915_modparams`, `i915_param_named*` macros, numerous `module_param*` declarations, `_param_print()` generic printer family, `i915_params_dump()`, `i915_params_copy()`, and `i915_params_free()`. Dependencies/integration: driven by the `I915_PARAMS_FOR_EACH` macro list from the header, plus dynamic debug classmap setup and driver-wide consumption of `i915_modparams`. Risks/study notes: string params require deep-copy/free handling; permissions and “unsafe” annotations encode runtime mutability policy, and comments explicitly steer mutable tuning toward debugfs rather than sysfs.
