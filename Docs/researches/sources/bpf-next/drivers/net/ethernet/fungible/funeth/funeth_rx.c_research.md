# Research: sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_rx.c

Source group: `group-002459-505e13fe63e6`
Grouped report: `Docs/researches/groups/group-002459-505e13fe63e6_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_rx.c`
Purpose: RX datapath for `funeth`, including page allocation/reuse, CQE processing, XDP execution, skb/GRO construction, NAPI polling, and RX queue creation/destruction.

Important symbols/configuration:
- Buffering constants:
  - `RX_MAX_FRAGS = 4`
  - `FUN_RX_HEADROOM`
  - page-ref batching: `EXTRA_PAGE_REFS`, `MIN_PAGE_REFS`
- Page reuse/cache helpers:
  - `refresh_refs()`, `cache_offer()`, `cache_get()`
  - `funeth_alloc_page()`, `funeth_free_page()`
- XDP:
  - `fun_run_xdp()`
  - `FUN_XDP_FLUSH_REDIR`, `FUN_XDP_FLUSH_TX`
- CQE and packet assembly:
  - `cqe_to_info()`, `info_to_cqe()`
  - `cqe_to_pkt_hash_type()`
  - `get_buf()`
  - `fun_gather_pkt()`
  - `fun_handle_cqe_pkt()`
  - `cqe_phase_mismatch()`, `advance_cq()`, `fun_process_cqes()`
- NAPI:
  - `fun_rxq_napi_poll()`
- Queue state:
  - `fun_rxq_alloc_bufs()`, `fun_rxq_free_bufs()`
  - `fun_rxq_init_cache()`, `fun_rxq_free_cache()`
  - `fun_rxq_set_bpf()`
  - `fun_rxq_create_sw()`, `fun_rxq_create_dev()`
  - `funeth_rxq_create()`, `funeth_rxq_free()`

Dependencies:
- Linux DMA, NAPI, GRO, XDP, page/frags, tracing.
- Internal queue/resource helpers from `funeth_txrx.h`, `fun_queue.h`, `funeth.h`.
- Tracepoint definitions in `funeth_trace.h`.

Integration role:
- Converts firmware CQEs and posted page buffers into Linux RX packets.
- Implements dual-mode delivery: conventional skb/GRO or XDP pass/redirect/tx/drop.
- Manages RX queue state transitions used by `funeth_main.c`.

Risks:
- RX memory model is subtle: page reference bookkeeping, spare buffer logic, cache reuse, and DMA sync directions must stay consistent.
- `fun_gather_pkt()` can return `0` meaning caller must not attach page refs directly; that split path is easy to misread.
- Multi-buffer packet handling relies on buffer offset and queue-full replenishment invariants.
- XDP path assumes headroom matches `FUN_XDP_HEADROOM` before running program.
- Drop/error path in `fun_handle_cqe_pkt()` manually returns/free refs; mistakes here would leak or double-free pages.

Study notes:
- The queue always tries to keep RQ full and only hands pages to the stack when a replacement page is already available.
- The data path is easiest to follow in this order: `fun_rxq_napi_poll()` -> `fun_process_cqes()` -> `fun_handle_cqe_pkt()` -> `fun_gather_pkt()` / `fun_run_xdp()`.
