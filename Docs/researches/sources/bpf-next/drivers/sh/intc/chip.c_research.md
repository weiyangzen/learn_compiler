# Research: sources/bpf-next/drivers/sh/intc/chip.c

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/sh/intc/chip.c`
- Purpose: `irq_chip` implementation for SH INTC IRQs: enable/disable, mask+ack, affinity, type/sense programming, and priority updates.
- Key symbols/config: `_intc_enable()`, `intc_disable()`, `intc_mask_ack()`, `intc_set_priority()`, `intc_set_type()`, and exported `intc_irq_chip`.
- Dependencies/integration: depends on descriptor lookup and handle tables from [`internals.h`](sources/bpf-next/drivers/sh/intc/internals.h), access helpers from [`access.c`](sources/bpf-next/drivers/sh/intc/access.c), and optional balancing.
- Risks: `intc_mask_ack()` writes inverted bit masks directly based on handle encoding and assumes register width/function are consistent; IRQ sense support is intentionally partial and build-conditional.
- Study notes: most “policy” lives here: priority semantics, wake/affinity interaction, and translation from Linux IRQ types to controller sense-field encodings.
