# Research: sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_irq.c

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_irq.c`
- Purpose: handles PXP-related interrupts and KCR interrupt enable/disable lifecycle.
- Important symbols: `intel_pxp_irq_handler()`, `intel_pxp_irq_enable()/disable()`, `__pxp_set_interrupts()`, and `pxp_irq_reset()`.
- Dependencies/integration: uses GT reserved crypto interrupt registers, `gt->irq_lock`, runtime PM include only indirectly via other session work, and queues `session_work`.
- Risks/study notes: termination IRQ marks software state invalid immediately and defers the actual teardown/restart flow to worker context. Disable path assumes session is already inactive and flushes pending work after masking/resetting interrupts.
