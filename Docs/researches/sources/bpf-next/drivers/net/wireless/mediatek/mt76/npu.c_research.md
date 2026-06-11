# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/npu.c

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/npu.c`
- Purpose: integrates `mt76` with Airoha NPU/PPE offload for RX/TX queues, TC flower offload, IRQ/NAPI handling, and NPU lifecycle. It manages NPU-specific DMA descriptors and wires NPU RX packets back into the normal `drv->rx_skb` path.
- Important symbols/integration: `mt76_npu_fill_rx_queue`, `mt76_npu_dequeue`, `mt76_npu_rx_poll`, `mt76_npu_rx_queue_init`, `mt76_npu_init/deinit`, and `mt76_npu_net_setup_tc` are the main entry points; dependencies include `airoha_npu_*`, `airoha_ppe_*`, `page_pool`, `NAPI`, RCU, and driver callbacks in `dev->drv`. Risks/study notes: RX dequeue assumes descriptor ownership bits are coherent, multi-frame assembly is partial, `mt76_npu_dma_add_buf` explicitly ignores unlinear SKBs, and the code is concurrency-heavy with mutex/RCU/IRQ/NAPI interactions.
