# Research: sources/bpf-next/drivers/dma/dmatest.c

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dmatest.c`
- DMA-engine self-test module that allocates per-channel kernel threads and exercises `DMA_MEMCPY`, `DMA_MEMSET`, `DMA_XOR`, and `DMA_PQ` paths with randomized or fixed offsets/lengths, then optionally verifies byte patterns.
- Key state is split between module params, `struct dmatest_params`, global `test_info`, per-channel `struct dmatest_chan`, and per-thread `struct dmatest_thread`; custom `module_param_cb()` handlers (`run`, `channel`, `wait`, `test_list`) make sysfs writes actively create/start/stop test threads.
- Integration depends on generic dmaengine APIs (`dma_request_channel`, `device_prep_*`, `dma_async_issue_pending`, `dmaengine_unmap_put`, `dmaengine_terminate_sync`) and on device capability/alignment fields such as `copy_align`, `fill_align`, `xor_align`, `pq_align`, `max_xor`, and `dma_maxpq()`.
- Main risks are concurrency and teardown edge cases: callbacks can arrive after thread cleanup (`dmatest_callback()` warns about possible corruption), `info->params.polled` is mutated while channels are added, and misconfiguration around alignment/transfer size/channel filtering causes early failure paths that the `run`/`channel` param logic must preserve.
