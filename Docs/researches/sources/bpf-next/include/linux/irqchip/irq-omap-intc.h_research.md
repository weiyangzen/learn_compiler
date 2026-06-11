# Research: sources/bpf-next/include/linux/irqchip/irq-omap-intc.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqchip/irq-omap-intc.h`
Purpose: OMAP INTC power-management/idle support declarations. Key symbols: pending-state query plus context save/restore and OMAP3 suspend/idle prepare/resume helpers. Dependencies: none beyond the prototypes. Risks/study notes: these hooks are likely used in low-level PM paths, so ordering relative to CPU idle/suspend code is the key thing to study in implementation.
