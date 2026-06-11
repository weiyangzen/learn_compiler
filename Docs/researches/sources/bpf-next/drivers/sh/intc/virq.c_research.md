# Research: sources/bpf-next/drivers/sh/intc/virq.c

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/sh/intc/virq.c`
- Purpose: support for virtual IRQ subgroups by allocating child IRQ descriptors that chain off a physical parent IRQ and test subgroup status bits in software.
- Key symbols/config: global `intc_irq_xlate[]`; `intc_irq_lookup()`, `intc_subgroup_init()`, `intc_finalize()`, `intc_virq_handler()`, and subgroup radix-tree tagging with `INTC_TAG_VIRQ_NEEDS_ALLOC`.
- Dependencies/integration: cooperates with controller registration in [`core.c`](sources/bpf-next/drivers/sh/intc/core.c) and encoded handle accessors from [`access.c`](sources/bpf-next/drivers/sh/intc/access.c).
- Risks: chained-IRQ setup is dynamic and stateful; subgroup allocation can fail when IRQ descriptors run out; radix-tree replacement and handler-data wiring must stay consistent.
- Study notes: this is the most specialized INTC file; focus on how subgroup enum IDs are initially tagged, later allocated real IRQs, then dispatched from the parent handler.
