# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_utils.h

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_utils.h`
- Purpose: shared utility macros and declarations.
- Important symbols/config: `MISSING_CASE`, `i915_probe_error`, `fetch_and_zero`, `check_user_mbz`, `__mask_next_bit`, `is_power_of_2_u64()`, CI taint helpers, `i915_run_as_guest()`, declarations for VT-d/stolen-access helpers.
- Dependencies/integration: broadly included; `check_user_mbz` and `fetch_and_zero` are especially common low-level idioms in this subset.
- Risks/study notes: several macros have side effects and should be used with simple lvalues/expressions only.
