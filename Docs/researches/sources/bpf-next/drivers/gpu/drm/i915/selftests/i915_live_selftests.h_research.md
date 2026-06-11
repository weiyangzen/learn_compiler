# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_live_selftests.h

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_live_selftests.h`
Purpose: declarative registry of live selftests.

Important symbols/configuration: `selftest(name, function)` macro list defines ordered live test IDs and module-parameter names via inclusion in `i915_selftest.c`; `sanitycheck` is first, `late_gt_pm` explicitly last.

Dependencies/integration: consumed multiple times by macro re-inclusion to build enums, dispatch tables, and module params.

Risks: order is semantic; renaming/reordering affects parameter names and execution sequence.

Study notes: this is not executable logic, but it is ABI-like for selftest selection and ordering.
