# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_pm.h

Source group: `group-001673-a5e71f4b8a5f`
Grouped report: `Docs/researches/groups/group-001673-a5e71f4b8a5f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_pm.h`
Header declaring the GEM PM entry points: suspend, late suspend, backup suspend, freeze, late freeze, resume, and idle work. It exposes the interface consumed by driver-level PM code and GT code, with no policy beyond function signatures. Study note: `i915_gem_idle_work_handler()` is declared here but not shown in this subset.
