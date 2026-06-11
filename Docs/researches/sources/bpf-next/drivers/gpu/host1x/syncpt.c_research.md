# Research: sources/bpf-next/drivers/gpu/host1x/syncpt.c

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/syncpt.c`
Implements generic syncpoint lifecycle and software state: allocation/freeing with optional wait-base reservation, save/restore across PM, max/min tracking, CPU increment/wait APIs, fence-based waits, ID lookup, and VBLANK reservation release. Key symbols are `host1x_syncpt_alloc/request/put`, `host1x_syncpt_incr_max`, `host1x_syncpt_wait`, `host1x_syncpt_save/restore`, and lookup helpers; dependencies include the hardware syncpoint ops, fence/interrupt code, and tracepoints. Integration role: central synchronization primitive for every submission and completion path. Risks/study notes: `min_val`/`max_val` semantics are easy to confuse, reserved syncpoints 26/27 are SoC-policy-driven, and `host1x_syncpt_wait()` deliberately does not trust `dma_fence_wait_timeout()` alone to decide timeout vs completion.
