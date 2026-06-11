# Research: sources/bpf-next/drivers/media/pci/saa7164/saa7164-cmd.c

Source group: `group-002173-69150f13d0d2`
Grouped report: `Docs/researches/groups/group-002173-69150f13d0d2_research.md`

## `sources/bpf-next/drivers/media/pci/saa7164/saa7164-cmd.c`
Builds the request/response command layer on top of the bus ring: sequence allocation, timeout tracking, response dequeue/signalling, request splitting across max bus payload, synchronous wait logic, and high-level `saa7164_cmd_send()`. Important symbols are `saa7164_cmd_alloc_seqno()/free_seqno()`, `saa7164_irq_dequeue()`, `saa7164_cmd_set()`, `saa7164_cmd_wait()`, and `saa7164_cmd_send()`; it depends on `saa7164_bus_set/get()`, per-sequence wait queues/locks, and firmware error-code conventions. Risks/study notes: concurrency is delicate, split responses and out-of-order responses are explicitly handled, timeouts can leave cleanup work on the bus, and some recovery paths return generic busy/timeout errors after partial transmission.
