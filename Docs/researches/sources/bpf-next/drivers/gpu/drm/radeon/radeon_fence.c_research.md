# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_fence.c

Source group: `group-001789-86fc15e1991e`
Grouped report: `Docs/researches/groups/group-001789-86fc15e1991e_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_fence.c`
- Purpose: GPU fence implementation for synchronization, signaling, wait paths, lockup detection, debugfs reporting, and reset triggering.
- Important symbols/configuration: core helpers `radeon_fence_write()/read()`, `radeon_fence_emit()`, `radeon_fence_process()`, `radeon_fence_wait_*()`, `radeon_fence_need_sync()/note_sync()`, `radeon_fence_driver_start_ring()/init()/fini()`, `radeon_fence_driver_force_completion()`. Exposes `dma_fence_ops` as `radeon_fence_ops`.
- Dependencies: DMA-fence framework, per-ring IRQ support, writeback/scratch register infrastructure, delayed workqueues, waitqueues, lockup checks via `radeon_ring_is_lockup()`, and debugfs.
- Integration role: Central GPU/CPU synchronization layer. Rings emit fences into writeback or scratch registers, waiters sleep on `fence_queue`, lockup checks advance signaled seqno or mark `rdev->needs_reset`, and reset paths consume that state.
- Risks: Concurrency is subtle: `exclusive_lock`, `fence_queue.lock`, IRQ refcounts, and delayed work interact. `-EDEADLK` is overloaded as “GPU reset needed”. Fence sequence wrap handling is manual and carefully commented; changes here are high-risk.
- Study notes: Understand three state values per ring: emitted `sync_seq[ring]`, observed `last_seq`, and optional cross-ring `sync_seq[other]`. The file also shows how reset pressure propagates into ordinary waiters.
