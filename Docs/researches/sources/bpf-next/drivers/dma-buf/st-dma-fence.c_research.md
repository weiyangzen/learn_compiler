# Research: sources/bpf-next/drivers/dma-buf/st-dma-fence.c

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dma-buf/st-dma-fence.c`
- Purpose: validates the base DMA fence primitive: signaling, callback registration/removal, status/error reporting, waits, stub fences, and callback races.
- Key symbols/config: `mock_fence()`, callback struct `simple_cb`, timer-driven wait test, multithreaded `race_signal_callback()`, top-level `dma_fence()`.
- Dependencies/integration: depends on core fence APIs, kthreads, timers, RCU-safe fence publication, and the shared selftest harness.
- Risks/study notes: the race test targets ordering between signaling and callback attachment across two threads, using RCU-published fence pointers and explicit callback completion waits. `mock_ops` omit custom release, intentionally exercising the core default release path.
