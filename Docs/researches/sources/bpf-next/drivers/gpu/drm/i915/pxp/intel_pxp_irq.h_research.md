# Research: sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_irq.h

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_irq.h`
- Purpose: defines PXP interrupt bits and declares IRQ helpers.
- Important symbols: `GEN12_DISPLAY_*` interrupt bits and `GEN12_PXP_INTERRUPTS` aggregate.
- Dependencies/integration: shared by IRQ handling and debugfs termination simulation.
- Risks/study notes: stubs under `CONFIG_DRM_I915_PXP` off mean call sites can stay unconditional.
