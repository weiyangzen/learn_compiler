# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_rx.c

Source group: `group-002531-34194a25e13e`
Grouped report: `Docs/researches/groups/group-002531-34194a25e13e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_rx.c`
Purpose: PF RX queue allocation, refill, hardware packet harvesting, and SKB construction. Key symbols/config: `octep_setup_oqs()`, `octep_oq_fill_ring_buffers()`, `octep_oq_refill()`, `octep_oq_check_hw_for_pkts()`, `__octep_oq_process_rx()`, and `octep_oq_process_rx()`; behavior depends on firmware RX offload flags to parse optional extended response headers. Dependencies/integration: uses queue sizing/threshold macros from `octep_config.h`, queue register setup via `oct->hw_ops.setup_oq_regs()`, and passes packets into NAPI/GRO via `napi_gro_receive()`. Risks/study notes: `build_skb()` failure handling is worth auditing because the head page has already been detached from DMA ownership before the failure path, large packets consume consecutive descriptors with manual bookkeeping, and refill failures only increment counters, so sustained memory pressure can starve RX.
