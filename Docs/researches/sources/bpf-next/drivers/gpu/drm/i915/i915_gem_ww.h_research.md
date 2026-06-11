# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_gem_ww.h

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_gem_ww.h`
Purpose and integration: header for the wound-wait context type and helper macro.

Important symbols/config: defines `struct i915_gem_ww_ctx`; exports init/fini/backoff/unlock; `for_i915_gem_ww()` wraps the common retry loop, using internal `__i915_gem_ww_fini()` to convert `-EDEADLK` into a backoff/retry protocol.

Risks and study notes: the macro hides control flow; reading call sites is easier if you expand it mentally as “init, loop on deadlock, backoff, finally unlock.” `__i915_gem_ww_fini()` intentionally preserves `-EDEADLK` until retry is exhausted.
