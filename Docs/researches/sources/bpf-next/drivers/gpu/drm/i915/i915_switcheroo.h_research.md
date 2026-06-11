# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_switcheroo.h

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_switcheroo.h`
- Purpose: minimal public interface for switcheroo registration.
- Important symbols/config: `i915_switcheroo_register()` and `i915_switcheroo_unregister()`.
- Dependencies/integration: included by driver init/teardown code.
- Risks/study notes: none beyond lifecycle ordering with driver registration.
