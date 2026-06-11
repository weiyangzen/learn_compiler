# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_rpm.h

Source group: `group-001655-6bd2b6aff79c`
Grouped report: `Docs/researches/groups/group-001655-6bd2b6aff79c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_rpm.h`
- Purpose: declares the display RPM wrapper API and provides scoped helper macros `__with_intel_display_rpm()` and `with_intel_display_rpm()`.
- Important details: the scope macro acquires a `struct ref_tracker *` in a single-iteration `for` loop and releases it in the loop increment expression. Risks/study notes: this is convenient but not fully RAII-safe in C, since `break`, `goto`, or `return` can bypass the release path.
