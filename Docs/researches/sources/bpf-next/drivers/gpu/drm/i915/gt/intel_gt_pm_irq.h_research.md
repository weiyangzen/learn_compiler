# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_pm_irq.h

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_pm_irq.h`
- Purpose: declarations for GT PM IRQ helpers.
- Important symbols: `gen6_gt_pm_*` APIs.
- Dependencies/integration: used by RPS/PM control logic.
- Risks/study notes: despite `gen6` prefix, helpers abstract multiple later register layouts too.
