# Research: sources/bpf-next/include/linux/dma-fence.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma-fence.h`
Purpose: core software synchronization primitive for async DMA-style completion tracking. It defines the base `struct dma_fence`, callback and ops types, signaling/waiting APIs, ordering helpers, and container-type detection.

Important symbols: `struct dma_fence`, `enum dma_fence_flag_bits`, `struct dma_fence_cb`, `struct dma_fence_ops`, init/release APIs, refcount helpers, RCU-safe getters, lock helpers, signaling and callback functions, wait functions, status/error helpers, timestamp helper, context allocation, and container checks (`dma_fence_is_array/chain/container`). Dependencies are extensive: RCU, waitqueues, krefs, timekeeping, seqfiles, and lockdep.

Integration role: this is the synchronization base reused by dma-buf, dma-resv, GPU/accelerator drivers, and fence-container types. Risks are high and explicitly documented: external data must not be touched after signaling without RCU protection, callbacks and `enable_signaling` race with last-reference release, sequence-number comparison has 32-bit vs 64-bit modes, and `error` must be set before signaling.

Study notes: the comments are essential. The distinction between “signaled flag”, “ops->signaled fastpath”, and actual software-signaling enablement is central to correct usage.
