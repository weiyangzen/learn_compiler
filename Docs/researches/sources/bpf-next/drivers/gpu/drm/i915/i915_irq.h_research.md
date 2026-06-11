# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_irq.h

Source group: `group-001690-b3676bad382f`
Grouped report: `Docs/researches/groups/group-001690-b3676bad382f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_irq.h`
Purpose: public IRQ API and shared helper declarations. Important symbols: lifecycle functions, RPS/GT helper prototypes, gen2 error/IRQ helpers, `intel_irqs_enabled()`, and exported `i915_display_irq_interface`. Integration role: connects the rest of i915 and display code to irq services without exposing implementation details. Study note: the header’s surface area shows which IRQ helpers are reused outside `i915_irq.c`.
