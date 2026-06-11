# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_hotplug_irq.h

Source group: `group-001663-1b37d7438444`
Grouped report: `Docs/researches/groups/group-001663-1b37d7438444_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_hotplug_irq.h`
Purpose: declarations for platform IRQ decode/setup functions and generic HPD programming helpers. Important API: per-platform handlers, `i915_hotplug_interrupt_update[_locked]()`, `intel_hpd_enable_detection()`, `intel_hpd_irq_setup()`, and `intel_hotplug_irq_init()`. Integration role: consumed by IRQ setup paths and by the hotplug core when storms force reprogramming. Study note: this header cleanly separates “decode IRQ source” from “process connector consequences”.
