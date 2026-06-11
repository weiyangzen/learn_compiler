# Research: sources/bpf-next/crypto/async_tx/async_xor.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/async_tx/async_xor.c`
- Implements async XOR and XOR-parity-check helpers for the async_tx layer, choosing a DMA engine when `async_tx_find_channel()` finds a `DMA_XOR`/`DMA_XOR_VAL` channel and alignment checks pass, otherwise falling back to CPU `xor_gen()`. Key entry points are exported `async_xor_offs()`, `async_xor()`, and `async_xor_val_offs()`; `do_async_xor()` chunks requests by `dma->max_xor`, maps pages through `dmaengine_unmap_data`, and chains descriptors with `ASYNC_TX_FENCE`/callback handling.
- Integration is with RAID/parity code that wants page-based XOR without caring whether work is offloaded. Risks/study notes: `submit` is mutated in-place across chunked submissions, DMA submission retries busy-spin until a descriptor appears, sync fallback assumes destination placement/flags (`ASYNC_TX_XOR_DROP_DST`, `ASYNC_TX_XOR_ZERO_DST`) are correct, and `src_list` may be temporarily overwritten unless `submit->scribble` is provided.
