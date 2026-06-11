# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_breadcrumbs_types.h

Source group: `group-001675-41816f7b3cd4`
Grouped report: `Docs/researches/groups/group-001675-41816f7b3cd4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_breadcrumbs_types.h`
- Purpose: defines `struct intel_breadcrumbs`, the state container for breadcrumb signaling and IRQ management.
- Important symbols: `ref`, `active`, `signalers`, `signaled_requests`, `irq_work`, `irq_enabled`, `irq_armed`, `irq_engine`, `irq_enable/disable`.
- Dependencies: engine types, wakeref type, kref/list/spinlock primitives.
- Integration role: shared data model used by breadcrumbs code, engine PM, and debug dumping.
- Risks: several fields are coupled to strict locking domains (`signalers_lock`, `irq_lock`) and to RCU visibility.
- Study notes: the block comment captures the intended “delegate bottom-half to first client” model and is useful context before reading implementation.
