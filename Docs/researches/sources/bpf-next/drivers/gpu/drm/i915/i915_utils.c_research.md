# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_utils.c

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_utils.c`
- Purpose: miscellaneous runtime helpers for CI tainting, VT-d detection, and direct stolen-memory access policy.
- Important symbols/config: `add_taint_for_CI()`, `i915_vtd_active()`, `i915_direct_stolen_access()`.
- Dependencies/integration: uses DRM logging, platform detection macros (`IS_METEORLAKE`), guest detection, uncore register reads, and the stolen-access register/macros from `i915_reg.h`.
- Risks: `i915_direct_stolen_access()` encodes a platform-specific workaround gate; wrong assumptions here could lead to unsafe BAR access on Meteor Lake guests/hosts.
- Study notes: `i915_vtd_active()` treats any guest as effectively VT-d protected, which is a policy choice rather than strict hardware probing.
