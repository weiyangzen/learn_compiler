# Research: sources/bpf-next/drivers/dma-buf/dma-fence.c

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/dma-fence.c`
- Purpose: implements the core DMA fence primitive: initialization, signaling, callbacks, waiting, lockdep signaling annotations, stub fences, and status/name helpers.
- Key symbols/config: global `dma_fence_stub`, `dma_fence_context_alloc()`, `dma_fence_signal*()`, `dma_fence_wait_timeout()`, `dma_fence_add/remove_callback()`, `dma_fence_default_wait()`, `dma_fence_set_deadline()`, `dma_fence_driver_name()`, `dma_fence_timeline_name()`.
- Dependencies/integration: integrates lockdep, RCU, tracepoints, wait scheduling, kref lifetime, and driver-provided `dma_fence_ops`.
- Risks/study notes: fence completion can legally detach ops after signaling if no custom release/wait exists. The lockdep annotations model cross-thread wait-vs-signal dependencies. Visible issue: `dma_fence_timeline_name()` returns `ops->get_driver_name(fence)` rather than `ops->get_timeline_name(fence)`, which looks like a likely bug in the shown code.
