# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/rx.c

Source group: `group-002641-bc146a1b4646`
Grouped report: `Docs/researches/groups/group-002641-bc146a1b4646_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/rx.c`
Falcon RX data path and RX queue lifecycle: buffer/page geometry (`ef4_rx_config_page_split`), DMA-backed refill (`ef4_init_rx_buffers`, `ef4_fast_push_rx_descriptors`), receive completion staging (`ef4_rx_packet` then `__ef4_rx_packet`), SKB/GRO delivery, and queue probe/init/fini. Important knobs are `rx_refill_threshold` (module param), `EF4_RX_MAX_FRAGS`, `EF4_RXD_HEAD_ROOM`, and the recycle-ring sizing split between IOMMU and non-IOMMU. It depends on DMA APIs, NAPI/GRO, NIC-specific callbacks (`ef4_nic_*`), filter helpers, and the selftest loopback hook. Main risks are tight page refcount/unmap ordering, the assumption that RX buffers complete in queue order, overlength handling with workaround-driven reset/leak behavior, and the staged “prefetch then flush previous packet” flow that is easy to misread when tracing ownership.
