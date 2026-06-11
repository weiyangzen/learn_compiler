# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_user.c

Source group: `group-001676-20f78ccf60da`
Grouped report: `Docs/researches/groups/group-001676-20f78ccf60da_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_user.c`
- Purpose: builds and exposes the user-visible engine map (UABI class/instance namespace), including stable naming, RB-tree lookup, legacy execbuf index mapping, and scheduler capability reporting.
- Important symbols/configuration: `intel_engine_lookup_user()` searches `i915->uabi_engines`; `intel_engine_add_user()` appends engines into a lockless llist during discovery; `uabi_classes[]` maps internal classes to `I915_ENGINE_CLASS_*`; `intel_engine_class_repr()` provides short names like `rcs`, `bcs`, `vcs`.
- `intel_engines_driver_register()` is the main registration pass: it drains/sorts pending engines, skips unrecoverable GTs, assigns `uabi_class`/`uabi_instance`, renames `engine->name`, inserts engines into the RB tree, sets `legacy_idx`, runs debug self-checks, then computes `i915->caps.scheduler`.
- Dependencies: engine flag bits from `intel_engine_types.h`, engine scheduler objects, GuC submission detection, RB/list/llist helpers, and `for_each_uabi_engine`.
- Integration role: this is the bridge between internal engine topology and the DRM userspace-facing engine enumeration used by query IOCTLs and scheduling capability exposure.
- Risks: ordering assumptions matter. The RB insertion logic assumes sorted manifest order after `list_sort()`, and `set_scheduler_caps()` assumes “all engines must agree” semantics, so mixed engine capabilities collapse to the intersection.
- Study notes: read the flow as `intel_engine_add_user()` during engine init, then `intel_engines_driver_register()` once enumeration is complete. The selftest block is valuable because it documents intended invariants for class/instance numbering and context-isolation consistency.
