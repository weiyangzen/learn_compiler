# Research: sources/bpf-next/io_uring/zcrx.c

Source group: `group-003896-9f1625317c33`
Grouped report: `Docs/researches/groups/group-003896-9f1625317c33_research.md`

## `sources/bpf-next/io_uring/zcrx.c`
- Purpose: implements io_uring zero-copy receive registration, buffer-area import/mapping, page-pool integration, control ops, and the TCP receive path that emits `io_uring_zcrx_cqe` completions.
- Important symbols/config: `IO_ZCRX_AREA_SUPPORTED_FLAGS`, `IO_DMA_ATTR`, `IO_RQ_MAX_ENTRIES`, `IO_SKBS_PER_CALL_LIMIT`, `ZCRX_FLUSH_BATCH`; core objects are `io_zcrx_ifq`, `io_zcrx_area`, `zcrx_rq`, and `memory_provider_ops io_uring_pp_zc_ops`.
- Dependencies: tightly coupled to io_uring internals (`io_ring_ctx`, mapped regions, deferred CQEs), net/page-pool APIs, DMA mapping, dma-buf import, TCP `tcp_read_sock`, and xarray-based `ctx->zcrx_ctxs`.
- Integration role: registration path is `io_register_zcrx()`/`import_zcrx()`; teardown is `io_terminate_zcrx()` plus `io_unregister_zcrx()`; data path is `io_zcrx_recv()` -> `io_zcrx_tcp_recvmsg()` -> skb/frag walkers; exported/imported handles use anon-inode `zcrx_box_fops`.
- Risks: heavy lifetime complexity across user refs, page-pool refs, xarray entries, mapped DMA state, and netdev ownership; correctness depends on lock ordering (`mmap_lock`, `pp_lock`, rq spinlock, freelist lock) and release/acquire ring synchronization; fallback copy path only works for kernel-readable non-dmabuf areas.
- Study notes: trace area creation/import first, then ring refill (`io_zcrx_ring_refill`/`io_zcrx_refill_slow`), then CQE production in `io_zcrx_queue_cqe`, then the mixed zero-copy/copy receive logic in `io_zcrx_recv_skb`.
