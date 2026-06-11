# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_params.c

Source group: `group-001654-e6ba7b10e23d`
Grouped report: `Docs/researches/groups/group-001654-e6ba7b10e23d_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_params.c`
- Purpose: owns the live module-parameter storage for display-specific `i915` knobs, registers those parameters with the kernel module system, and provides dump/copy/free helpers for the parameter struct.
- Important symbols: `intel_display_modparams` is the single static backing store; `intel_display_param_named()` vs `_unsafe()` decide which kernel module-param API is used; `intel_display_params_dump()`, `intel_display_params_copy()`, and `intel_display_params_free()` are the public lifecycle helpers.
- Configuration pattern: defaults come from `INTEL_DISPLAY_PARAMS_FOR_EACH()` in the header, so declaration, initialization, dump, copy, and free logic all expand from the same X-macro source. The file-level comment enforces the policy that sysfs perms should normally stay `0400`, with runtime mutation expected via debugfs instead.
- Dependencies: Linux module-param APIs, `kstrdup`/`kfree`, `drm_printer`, and C11 `_Generic` dispatch for type-specific print/dup/free helpers.
- Integration role: `intel_power_domains_init()` in `intel_display_power.c` consumes values from `display->params` such as `disable_power_well` and `enable_dc`; this file is where those values originate and where string params get safely duplicated into per-device copies.
- Risks: the parameter inventory is duplicated across module-param declarations here and the X-macro list in the header; mismatches would be subtle. `intel_display_params_copy()` uses `GFP_ATOMIC` for string duplication, so allocation failures are not surfaced and could silently yield `NULL` members.
- Study notes: treat this as the “materialization” layer for the declarative list in the header; the `_Generic` helpers are the key reason the X-macro can drive multiple operations without hand-written per-field code.
