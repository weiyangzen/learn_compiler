# Research: sources/bpf-next/include/drm/intel/intel_gmd_interrupt_regs.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/intel/intel_gmd_interrupt_regs.h`
Register-definition header for multiple Intel interrupt domains, mixing legacy i915 interrupt bits with GEN8 master IRQ, GEN11 GU misc, SCPD0, and Valleyview display interrupt registers. It depends on external register macros like `_MMIO`, `I915_IRQ_REGS`, and `VLV_DISPLAY_BASE`, and integrates as a constants layer for ISR/IMR/IER code; the main risk is cross-generation name reuse on identical bit positions, so consumers must pick symbols by platform block, not by bit number alone.
