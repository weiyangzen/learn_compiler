# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_network.h

Source group: `group-002426-c39d5d394b2f`
Grouped report: `Docs/researches/groups/group-002426-c39d5d394b2f_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_network.h`
- Purpose: defines LiquidIO NIC-side per-interface state (`struct lio`), RX/TX buffer helpers, gather-list support, queue-control helpers, and network-facing utility APIs.
- Important symbols: `struct lio` is the central per-netdev state with queue mappings, gather lists, capabilities, PTP state, work items, and link information; `struct octnic_gather` models SG lists for TX; `recv_buffer_*` helpers manage page-backed RX buffers stored through `skb->cb`.
- Buffer model: RX uses page-backed buffers with half-page flip/recycle (`LIO_RXBUFFER_SZ`), DMA address caching in `struct octeon_skb_page_info`, and `lio_map_ring()` to produce device DMA pointers.
- Integration role: glue between Linux networking and lower-level IQ/DROQ/response code. Queue wake/stop helpers call into IQ stats macros and Linux subqueue APIs.
- Risks: the code overloads `skb->cb` with page metadata, so any competing user of `skb->cb` in adjacent paths would break assumptions. `recv_buffer_recycle()` hard-rejects buffers if NUMA node or refcount changed, which can increase RX allocation churn under memory pressure.
- Study notes: `wait_for_pending_requests()` and `wake_txqs()` show how higher-level shutdown and BQL/IQ completion feed back into networking state.
