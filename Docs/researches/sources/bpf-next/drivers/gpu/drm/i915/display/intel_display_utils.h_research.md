# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_utils.h

Source group: `group-001655-6bd2b6aff79c`
Grouped report: `Docs/researches/groups/group-001655-6bd2b6aff79c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_utils.h`
- Purpose: utility macro/header layer exposing `MISSING_CASE`, `fetch_and_zero`, frequency helpers, and the guest/VT-d query prototypes.
- Important details: `fetch_and_zero(ptr)` is a simple destructive read used by reset code, and `KHz`/`MHz` are plain arithmetic macros. Risks/study notes: `fetch_and_zero` is not atomic despite the name, and the frequency macros have no overflow/type protection.
