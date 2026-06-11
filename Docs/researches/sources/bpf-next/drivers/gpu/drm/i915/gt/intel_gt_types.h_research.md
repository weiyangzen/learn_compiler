# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_types.h

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_types.h`
- Purpose: central GT data-model definition covering topology, PM, IRQ shadow state, engines, VM, requests/timelines, MCR steering, sysfs, defaults, and auxiliary subsystems.
- Important symbols: `struct intel_gt`, `struct intel_gt_definition`, enums `intel_steering_type`, `intel_submission_method`, `intel_gt_type`, scratch fields, `struct gt_defaults`, embedded `intel_gt_info`.
- Dependencies/integration: every GT module depends on this layout; embeds uc/gsc/wopcm, RC6/RPS/LLC, reset, wakeref, buffer pool, migrate, perf, GGTT link, and per-engine/class maps.
- Risks/study notes: this is the integration nexus; many fields have lifetime or locking contracts implied by other files (`irq_lock` pointer, `mcr_lock`, timeline locks, `awake`, `default_steering`, `engine_class` indexing). Understanding the struct layout is the fastest way to map subsystem ownership and GT state transitions.
