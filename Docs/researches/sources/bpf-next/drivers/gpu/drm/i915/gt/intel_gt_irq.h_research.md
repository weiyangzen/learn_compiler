# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_irq.h

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_irq.h`
- Purpose: declarations and small helpers for GT IRQ support.
- Important symbols: `GEN8_GT_IRQS`, `intel_engine_cs_irq()`, `intel_engine_set_irq_handler()`, plus generation-specific handler/reset/postinstall declarations.
- Dependencies/integration: used by engine init and higher-level IRQ plumbing.
- Risks/study notes: `intel_engine_set_irq_handler()` uses `smp_store_mb()` because engines can see live interrupts during setup.
