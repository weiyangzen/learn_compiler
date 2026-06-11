# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/rx_common.c

Source group: `group-002647-2daa79931935`
Grouped report: `Docs/researches/groups/group-002647-2daa79931935_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/rx_common.c`
- Purpose: shared RX queue management and filtering support: page recycle ring, descriptor refill, queue probe/init/fini/remove, GRO frag delivery, default RSS indirection, multicast/filter helpers, and accelerated RFS bookkeeping.
- Important symbols/configuration: module param `rx_refill_threshold`, recycle helpers `efx_reuse_page()` / `efx_siena_recycle_rx_pages()`, queue lifecycle functions, `efx_init_rx_buffers()`, `efx_siena_fast_push_rx_descriptors()`, `efx_siena_rx_packet_gro()`, `efx_siena_filter_spec_hash()/equal()`, and ARFS helpers under `CONFIG_RFS_ACCEL`.
- Dependencies: DMA/page APIs, `xdp_rxq_info`, filter callback table in `efx->type`, and queue sizing constants from headers.
- Integration role: owns RX memory provisioning and reclaim strategy, feeds descriptors to hardware, and provides the software side of filter/RFS features.
- Risks: recycle ring ownership is subtle and only the last buffer in a page may return the page to the ring; slow-fill fallback uses a timer and can leave the queue temporarily underfilled; filter hash/equality depend on struct tail layout from `outer_vid` onward; ARFS insertion is asynchronous and uses sentinel filter IDs to manage races/failures.
- Study notes: `efx_init_rx_buffers()` and `efx_siena_fast_push_rx_descriptors()` explain buffer geometry; the `CONFIG_RFS_ACCEL` block explains how NIC filter entries are tied back to kernel flow steering.
