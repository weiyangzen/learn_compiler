# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/bufq/src/bufq.c

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/bufq/src/bufq.c`
Implements host/SP queue-handle setup and dynamic buffer-type mapping. It maintains global queue handles for all host↔SP buffer/event/tag-command queues, reserves queue A/B for parameter traffic, initializes remote queue descriptors using offsets into `struct host_sp_queues`, and provides enqueue/dequeue wrappers plus usage dumps. Dependencies include SP firmware metadata, generic queue/event APIs, and debug tracing. Risks: global mutable state is unsynchronized, `assert` enforces many invariants, and queue mapping will hard-fail if all dynamic queues are consumed.
