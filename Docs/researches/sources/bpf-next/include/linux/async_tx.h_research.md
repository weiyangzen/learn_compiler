# Research: sources/bpf-next/include/linux/async_tx.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/async_tx.h`
- Purpose: async transaction offload interface on top of DMAEngine for XOR, memcpy, RAID6 syndrome, recovery, and callback chaining.
- Important symbols: `struct dma_chan_ref`, `enum async_tx_flags`, `struct async_submit_ctl`, channel-selection helpers, `async_tx_issue_pending[_all]`, `init_async_submit()`, and the family of `async_*` operation prototypes.
- Dependencies/integration: tightly coupled to DMAEngine, optional `CONFIG_DMA_ENGINE`, `CONFIG_HAS_DMA`, and possible arch-specific `async_tx_find_channel`.
- Risks/study notes: synchronous fallback behavior is built into the API shape, so callers must understand flags like `ASYNC_TX_XOR_DROP_DST` and dependency/callback semantics. Stubbed or inlined-away behavior changes performance characteristics drastically while preserving call sites.
