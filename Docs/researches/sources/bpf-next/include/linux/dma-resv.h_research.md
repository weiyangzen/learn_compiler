# Research: sources/bpf-next/include/linux/dma-resv.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma-resv.h`
Purpose: reservation-object API used by dma-buf and driver memory managers to track and query synchronization fences by usage class.

Important symbols: `enum dma_resv_usage`, helper `dma_resv_usage_rw()`, `struct dma_resv`, `struct dma_resv_iter`, iterator helpers/macros, lock wrappers (`dma_resv_lock*`, `dma_resv_unlock`, `dma_resv_trylock`), and fence-management APIs such as `dma_resv_reserve_fences()`, `dma_resv_add_fence()`, `dma_resv_get_fences()`, `dma_resv_wait_timeout()`, and `dma_resv_set_deadline()`. Dependencies are ww_mutex, seqlock/RCU-style iteration, and dma-fence.

Integration role: buffer owners record pending work fences with usage levels (`KERNEL`, `WRITE`, `READ`, `BOOKKEEP`), and importers/query code retrieve the relevant subset for implicit or explicit synchronization. Risks: usage ordering is nontrivial but critical, unlocked iterators can restart under modification, and callers must reserve fence slots before reaching points of no return in submission.

Study notes: the comments explain the semantics better than the types do; understanding promotion rules and iterator restart behavior is key.
