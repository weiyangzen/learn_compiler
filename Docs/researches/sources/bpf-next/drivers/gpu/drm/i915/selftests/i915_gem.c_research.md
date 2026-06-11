# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_gem.c

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_gem.c`
- Purpose: GEM live selftests covering suspend/hibernate-like flows and WW context object locking.
- Important symbols: `switch_to_context()`, `simulate_hibernate()`, `igt_pm_prepare/suspend/hibernate/resume()`, `igt_gem_suspend()`, `igt_gem_hibernate()`, and `igt_gem_ww_ctx()`.
- Dependencies/integration: exercises runtime PM, GGTT suspend/resume, GEM suspend/freeze paths, private PAT reinit on gen8+, mock file/context helpers, and object WW locking helpers.
- Risks/study notes: “hibernate” is simulated by manually trashing stolen memory after suspend/freeze because CI does not do full S4. Test correctness depends on being able to switch back into a live context after resume.
