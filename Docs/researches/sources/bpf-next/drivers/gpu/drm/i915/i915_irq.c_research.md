# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_irq.c

Source group: `group-001690-b3676bad382f`
Grouped report: `Docs/researches/groups/group-001690-b3676bad382f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_irq.c`
Purpose: central interrupt implementation across many Intel GPU generations, covering init/reset/postinstall, top-half handlers, suspend/resume, and a few related work items like Ivybridge L3 parity reporting. Key symbols: per-platform handlers (`i915_irq_handler`, `i965_irq_handler`, `ilk_irq_handler`, `gen8_irq_handler`, `gen11_irq_handler`, `dg1_irq_handler`, etc.), `intel_irq_install()/uninstall()`, `intel_irq_suspend()/resume()`, helper reset/init routines for gen2 error/IRQ blocks, and exported `i915_display_irq_interface`. Dependencies/integration: glues uncore MMIO, GT IRQ handling, display IRQ handling, runtime PM assertions, request_irq/free_irq, and PMU interrupt accounting; platform selection is done by `intel_irq_handler()/reset()/postinstall()`. Risks/study notes: race avoidance is the main theme, especially master-interrupt disable/ack/re-enable sequencing and edge-trigger quirks; understanding this file requires tracking per-generation register topology and which sub-handlers own GT, display, PM, hotplug, and error bits.
