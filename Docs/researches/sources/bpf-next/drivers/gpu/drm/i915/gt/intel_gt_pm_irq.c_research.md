# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_pm_irq.c

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_pm_irq.c`
- Purpose: PM interrupt mask/enable programming for gen6+ GT PM events.
- Important symbols: `gen6_gt_pm_unmask_irq()`, `gen6_gt_pm_mask_irq()`, `gen6_gt_pm_enable_irq()`, `gen6_gt_pm_disable_irq()`, `gen6_gt_pm_reset_iir()`, internal `write_pm_imr()` / `write_pm_ier()`.
- Dependencies/integration: programs different registers for gen6, gen8, and gen11+ layouts while maintaining `gt->pm_imr` and `gt->pm_ier` shadow state under `irq_lock`.
- Risks/study notes: gen11 PM interrupts live in upper register halfwords, so shifting is easy to get wrong; reset writes IIR twice then posts a read.
