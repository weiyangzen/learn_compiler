# Research: sources/bpf-next/include/linux/mfd/si476x-core.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/si476x-core.h`
Primary SI476x core interface with device state, locking/wait queues, power-state model, frequency conversion helpers, command argument/report structs, command prototypes, and property IDs. Important dependencies include V4L2, MFD core, regulators, kfifo, and platform/report headers; the core object coordinates radio/codec cells, asynchronous CTS/STC handling, RDS draining, and diversity mode. Risks are concurrency-heavy: command serialization, mixed IRQ/polling behavior, and unit conversion between Hz, 10/1 kHz command units, and V4L2’s 62.5 Hz scale.
