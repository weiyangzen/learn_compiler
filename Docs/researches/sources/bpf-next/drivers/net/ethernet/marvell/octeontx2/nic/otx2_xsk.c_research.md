# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_xsk.c

Source group: `group-002542-0d28d597c304`
Grouped report: `Docs/researches/groups/group-002542-0d28d597c304_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_xsk.c`
- Purpose: AF_XDP zero-copy pool lifecycle, XSK wakeups, RX buffer sourcing from XSK pools, and zero-copy TX submission.
- Important symbols: `otx2_xsk_pool_enable()/disable()/setup()`, `otx2_xsk_pool_alloc_buf()`, `otx2_xsk_wakeup()`, `otx2_zc_napi_handler()`, and the internal `otx2_clean_up_rq()`.
- Dependencies: XDP socket driver APIs, mailbox AQ disable operations, RX/TX cleanup helpers from the main datapath.
- Integration role: plugs AF_XDP buffers into queue provisioning and replaces normal refill/RSS behavior for selected queue IDs.
- Risks: queue reconfiguration is destructive to existing RX state and depends on `otx2_clean_up_rq()` fully draining buffers. `otx2_xsk_ctx_disable()` writes RQ/aura/pool state directly; failure sequencing matters.
- Study notes: track queue ID translation carefully: RX queue `qidx` maps to TX SQ `qidx + hw.tx_queues` for XSK TX.
