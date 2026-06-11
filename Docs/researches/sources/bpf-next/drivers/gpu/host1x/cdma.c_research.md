# Research: sources/bpf-next/drivers/gpu/host1x/cdma.c

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/cdma.c`
Implements software-side command DMA queueing: push-buffer allocation/mapping, blocking waits, timeout bookkeeping, sync-queue cleanup, and submission lifecycle (`host1x_cdma_begin/push/push_wide/end/update`). Key state is `push_buffer.{pos,fence,size,dma}`, `host1x_cdma.event`, `sync_queue`, and timeout fields; it depends on hardware op wrappers from `dev.h`, job lifetime helpers, syncpoints, DMA/IOMMU APIs, and tracepoints. Integration role is central: channel submit code fills the push buffer here, while interrupt/worker paths call `update_cdma_locked()` to retire jobs. Risks/study notes: ring semantics are nontrivial (`fence == pos` means full), timeout recovery rewrites queued opcodes in place, and correctness relies on lock/completion ordering plus barriers like `wmb()`.
