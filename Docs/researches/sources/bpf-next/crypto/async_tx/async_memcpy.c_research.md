# Research: sources/bpf-next/crypto/async_tx/async_memcpy.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/async_tx/async_memcpy.c`
- Purpose: implements async-or-sync page memcpy using DMA engines when possible and CPU fallback otherwise.
- Important symbols: `async_memcpy()` chooses a DMA channel with `async_tx_find_channel()`, checks alignment with `is_dma_copy_aligned()`, maps source/destination pages into `dmaengine_unmap_data`, prepares `device_prep_dma_memcpy()`, and falls back to `kmap_atomic()` + `memcpy()` + `async_tx_sync_epilog()`.
- Dependencies/integration: depends on DMA engine APIs and the async_tx submission protocol; returns a `dma_async_tx_descriptor *` when asynchronous.
- Risks: alignment and mapping constraints silently push callers onto the synchronous path; correct dependency handling relies on quiescing `submit->depend_tx` before CPU fallback.
- Study notes: this is the simplest async_tx primitive and a good starting point before reading parity code.
