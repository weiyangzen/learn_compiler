# Research: sources/bcc/libbpf-tools/hardirqs.h

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/hardirqs.h`
Shared schema for hard IRQ aggregation. `struct irq_key` is IRQ name plus optional CPU discriminator; `struct info` holds count, total/max time, and histogram slots. `MAX_SLOTS` is 20, which constrains distribution range relative to the futex tool.
