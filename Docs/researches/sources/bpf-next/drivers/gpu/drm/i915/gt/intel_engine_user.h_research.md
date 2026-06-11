# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_user.h

Source group: `group-001676-20f78ccf60da`
Grouped report: `Docs/researches/groups/group-001676-20f78ccf60da_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_user.h`
- Purpose: small public interface for the user-engine registration/lookup layer.
- Important symbols/configuration: declarations for `intel_engine_lookup_user()`, `intel_engines_has_context_isolation()`, `intel_engine_add_user()`, `intel_engines_driver_register()`, and `intel_engine_class_repr()`.
- Dependencies: only forward declarations for `drm_i915_private` and `intel_engine_cs`, plus `u8` from `<linux/types.h>`.
- Integration role: lets other GT/driver code register engines during init, finalize UABI exposure, and perform user-class lookups without depending on the `.c` internals.
- Risks: none in the header itself; the main constraint is callers must respect the registration lifecycle implied by the implementation.
- Study notes: this header marks the minimal API surface for engine-to-userspace naming and lookup.
