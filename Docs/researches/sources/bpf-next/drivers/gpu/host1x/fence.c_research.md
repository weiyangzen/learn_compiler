# Research: sources/bpf-next/drivers/gpu/host1x/fence.c

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/fence.c`
Implements `dma_fence` objects backed by syncpoint thresholds. Important behavior is in `host1x_syncpt_fence_enable_signaling()`, `host1x_fence_signal()`, timeout work, and `host1x_fence_create/cancel`; it depends on syncpoint expiration checks and interrupt queue management. Integration role: turns host1x progress into standard Linux fence objects for async completion and wait paths. Risks/study notes: reference ownership is intentionally split across caller, interrupt path, and timeout path; `atomic_xchg(&signaling, 1)` is the race-resolution mechanism to study.
